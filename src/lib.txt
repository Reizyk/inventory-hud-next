//! Inventory HUD Next for Horizon:
//! - Armor & Equipment HUD (around hotbar or corners, %, durability, damage, fraction,
//!   empty inventory slots counter, bow/crossbow arrow counter, held item stack counter)
//! - Inventory HUD (3x9 main inventory preview, horizontal/vertical, mini mode, opacity & offsets)
//! - Potions / Status Effects HUD (vanilla icons, localized names, Roman numerals, MM:SS timers)
//! - Native Horizon Settings menu & rebindable Controls keybinds (O / I / U).

use mod_api::{
    ActiveEffect, ClientHost, ClientTickPostEvent, DrawContext, EquipmentSlot, Hand, Hooks,
    Identifier, ItemKey, ItemStack, KeyRegistration, LivingRef, Registrar, RegistrationContext,
    RenderGuiPostEvent, SettingSpec,
};
use std::sync::atomic::{AtomicBool, Ordering};

const MOD_ID: &str = "inventory_hud_next";

const GREEN: u32 = 0xFF55_FF55;
const WHITE: u32 = 0xFFFF_FFFF;
const LIGHT_GRAY: u32 = 0xFFCC_CCCC;
const ORANGE: u32 = 0xFFFF_AA00;
const RED: u32 = 0xFFFF_5555;
const AQUA: u32 = 0xFF55_FFFF;

const KEY_TOGGLE_INV: &str = "toggle_inventory";
const KEY_TOGGLE_ARMOR: &str = "toggle_armor";
const KEY_TOGGLE_POTIONS: &str = "toggle_potions";

fn durability_percent(remaining: u32, max_damage: u32) -> u32 {
    if max_damage == 0 || remaining == 0 {
        return 0;
    }
    let rem = u64::from(remaining);
    let max = u64::from(max_damage);
    let pct = ((rem * 100) + (max / 2)) / max;
    (pct.clamp(1, 100)) as u32
}

fn durability_color(pct: u32) -> u32 {
    if pct >= 80 {
        GREEN
    } else if pct >= 50 {
        WHITE
    } else if pct >= 20 {
        ORANGE
    } else {
        RED
    }
}

fn format_durability(remaining: u32, max_damage: u32, damage: u32, mode: u32) -> (String, u32) {
    let pct = durability_percent(remaining, max_damage);
    let color = durability_color(pct);
    let text = match mode {
        1 => format!("{remaining}"),
        2 => format!("-{damage}"),
        3 => format!("{remaining}/{max_damage}"),
        _ => format!("{pct}%"),
    };
    (text, color)
}

fn format_duration(ticks: i32) -> (String, u32) {
    if ticks < 0 {
        return ("∞".to_owned(), AQUA);
    }
    let total_secs = if ticks == 0 {
        0
    } else {
        ticks.saturating_add(19) / 20
    };
    let color = if total_secs <= 10 {
        RED
    } else if total_secs <= 20 {
        ORANGE
    } else {
        WHITE
    };
    let mins = total_secs / 60;
    let secs = total_secs % 60;
    if mins >= 60 {
        let hours = mins / 60;
        let rem_mins = mins % 60;
        (format!("{hours}h{rem_mins:02}"), color)
    } else {
        (format!("{mins}:{secs:02}"), color)
    }
}

fn roman_numeral(level: i32) -> String {
    match level {
        1 => "I".to_owned(),
        2 => "II".to_owned(),
        3 => "III".to_owned(),
        4 => "IV".to_owned(),
        5 => "V".to_owned(),
        6 => "VI".to_owned(),
        7 => "VII".to_owned(),
        8 => "VIII".to_owned(),
        9 => "IX".to_owned(),
        10 => "X".to_owned(),
        n => format!("{n}"),
    }
}

fn humanize_id_path(path: &str) -> String {
    path.split('_')
        .filter(|part| !part.is_empty())
        .map(|part| {
            let mut chars = part.chars();
            match chars.next() {
                Some(first) => format!("{}{}", first.to_uppercase(), chars.as_str()),
                None => String::new(),
            }
        })
        .collect::<Vec<_>>()
        .join(" ")
}

fn with_alpha(rgb: u32, opacity_pct: f64) -> u32 {
    let clamped = if opacity_pct.is_finite() {
        opacity_pct.clamp(0.0, 100.0)
    } else {
        0.0
    };
    let alpha = ((clamped * 255.0 / 100.0).round() as u32).min(255);
    (alpha << 24) | (rgb & 0x00FF_FFFF)
}

fn is_empty_stack(host: &dyn ClientHost, stack: &ItemStack) -> bool {
    stack.count() == 0 || stack.item().id(host) == "minecraft:air"
}

fn get_living(host: &dyn ClientHost) -> Option<LivingRef> {
    host.camera_entity()
        .and_then(|entity| host.living(entity))
        .or_else(|| {
            host.local_player()
                .and_then(|player| host.living(player.entity()))
        })
}

fn collect_equipment(
    host: &dyn ClientHost,
    living: Option<LivingRef>,
) -> Vec<(EquipmentSlot, ItemStack)> {
    let mut stacks = Vec::with_capacity(6);
    if let Some(living) = living {
        let slots = [
            EquipmentSlot::Head,
            EquipmentSlot::Chest,
            EquipmentSlot::Legs,
            EquipmentSlot::Feet,
            EquipmentSlot::MainHand,
            EquipmentSlot::OffHand,
        ];
        for slot in slots {
            let stack = living.equipment(host, slot).or_else(|| match slot {
                EquipmentSlot::MainHand => host.local_held_stack(Hand::Main),
                EquipmentSlot::OffHand => host.local_held_stack(Hand::Off),
                _ => None,
            });
            if let Some(stack) = stack
                && !is_empty_stack(host, &stack)
            {
                stacks.push((slot, stack));
            }
        }
    } else {
        for (slot, hand) in [
            (EquipmentSlot::MainHand, Hand::Main),
            (EquipmentSlot::OffHand, Hand::Off),
        ] {
            if let Some(stack) = host.local_held_stack(hand)
                && !is_empty_stack(host, &stack)
            {
                stacks.push((slot, stack));
            }
        }
    }
    stacks
}

fn is_bow_or_crossbow(id: &str) -> bool {
    matches!(id, "minecraft:bow" | "minecraft:crossbow")
}

fn is_arrow(id: &str) -> bool {
    matches!(
        id,
        "minecraft:arrow" | "minecraft:spectral_arrow" | "minecraft:tipped_arrow"
    )
}

fn count_arrows(host: &dyn ClientHost, inv: &[Option<ItemStack>], offhand: Option<&ItemStack>) -> u32 {
    let mut total = 0u32;
    for stack in inv.iter().flatten() {
        if stack.count() > 0 && is_arrow(&stack.item().id(host)) {
            total = total.saturating_add(stack.count());
        }
    }
    if let Some(stack) = offhand
        && stack.count() > 0
        && is_arrow(&stack.item().id(host))
    {
        total = total.saturating_add(stack.count());
    }
    total
}

fn count_matching_item(
    key: ItemKey,
    inv: &[Option<ItemStack>],
    offhand: Option<&ItemStack>,
) -> u32 {
    let mut total = 0u32;
    for stack in inv.iter().flatten() {
        if stack.count() > 0 && stack.item() == key {
            total = total.saturating_add(stack.count());
        }
    }
    if let Some(stack) = offhand
        && stack.count() > 0
        && stack.item() == key
    {
        total = total.saturating_add(stack.count());
    }
    total
}

fn empty_slots_icon(host: &dyn ClientHost) -> Option<ItemStack> {
    for candidate in ["minecraft:bundle", "minecraft:chest"] {
        if let Ok(id) = Identifier::parse(candidate)
            && let Some(key) = host.item_key(&id)
            && let Some(stack) = ItemStack::new(key, 1)
        {
            return Some(stack);
        }
    }
    None
}

/// Computes non-overlapping left/right icon X positions around the 182px hotbar
/// so long labels (e.g. "2013/2031" or "99% (64)") never collide with the hotbar or icons.
fn compute_hotbar_columns(
    screen_w: f32,
    icon_size: f32,
    max_left_text_w: f32,
    max_right_text_w: f32,
) -> (f32, f32, f32) {
    let cx = screen_w * 0.5;
    let hotbar_left = cx - 91.0;
    let hotbar_right = cx + 91.0;

    let left_col_w = (icon_size + 3.0 + max_left_text_w + 4.0).max(48.0);
    let left_icon_x = (hotbar_left - left_col_w).max(4.0);
    let left_text_x = left_icon_x + icon_size + 3.0;

    let right_text_gap = (max_right_text_w + 7.0).max(32.0);
    let right_icon_x = (hotbar_right + right_text_gap).min((screen_w - icon_size - 4.0).max(4.0));

    (left_icon_x, left_text_x, right_icon_x)
}

struct HudEntry {
    slot: EquipmentSlot,
    stack: ItemStack,
    label: String,
    color: u32,
}

#[derive(Default)]
struct InventoryHudNextMod {
    flip_inventory: AtomicBool,
    flip_armor: AtomicBool,
    flip_potions: AtomicBool,
}

impl InventoryHudNextMod {
    fn register_settings(r: &mut dyn Registrar) {
        let cat_general = "inventory_hud_next.category.general";
        let cat_armor = "inventory_hud_next.category.armor";
        let cat_inv = "inventory_hud_next.category.inventory";
        let cat_potions = "inventory_hud_next.category.potions";

        // General
        let _ = r.register_setting(SettingSpec::toggle(
            "enabled",
            "inventory_hud_next.setting.enabled",
            true,
        ));
        let _ = r.categorize_setting("enabled", cat_general);

        let _ = r.register_setting(SettingSpec::toggle(
            "hide_in_f3",
            "inventory_hud_next.setting.hide_in_f3",
            true,
        ));
        let _ = r.categorize_setting("hide_in_f3", cat_general);

        // Armor & Tools HUD
        let _ = r.register_setting(SettingSpec::toggle(
            "armor_enabled",
            "inventory_hud_next.setting.armor_enabled",
            true,
        ));
        let _ = r.categorize_setting("armor_enabled", cat_armor);

        let _ = r.register_setting(SettingSpec::choice(
            "armor_mode",
            "inventory_hud_next.setting.armor_mode",
            [
                "inventory_hud_next.mode.percent",
                "inventory_hud_next.mode.remaining",
                "inventory_hud_next.mode.damage",
                "inventory_hud_next.mode.fraction",
            ],
            0,
        ));
        let _ = r.categorize_setting("armor_mode", cat_armor);

        let _ = r.register_setting(SettingSpec::choice(
            "armor_layout",
            "inventory_hud_next.setting.armor_layout",
            [
                "inventory_hud_next.armor_layout.hotbar",
                "inventory_hud_next.armor_layout.bottom_right",
                "inventory_hud_next.armor_layout.top_left",
                "inventory_hud_next.armor_layout.top_right",
                "inventory_hud_next.armor_layout.bottom_left",
            ],
            0,
        ));
        let _ = r.categorize_setting("armor_layout", cat_armor);

        let _ = r.register_setting(SettingSpec::toggle(
            "show_empty_slots",
            "inventory_hud_next.setting.show_empty_slots",
            true,
        ));
        let _ = r.categorize_setting("show_empty_slots", cat_armor);

        let _ = r.register_setting(SettingSpec::toggle(
            "show_arrow_count",
            "inventory_hud_next.setting.show_arrow_count",
            true,
        ));
        let _ = r.categorize_setting("show_arrow_count", cat_armor);

        let _ = r.register_setting(SettingSpec::toggle(
            "show_item_count",
            "inventory_hud_next.setting.show_item_count",
            true,
        ));
        let _ = r.categorize_setting("show_item_count", cat_armor);

        // Inventory HUD (3x9)
        let _ = r.register_setting(SettingSpec::toggle(
            "inv_enabled",
            "inventory_hud_next.setting.inv_enabled",
            true,
        ));
        let _ = r.categorize_setting("inv_enabled", cat_inv);

        let _ = r.register_setting(SettingSpec::choice(
            "inv_layout",
            "inventory_hud_next.setting.inv_layout",
            [
                "inventory_hud_next.layout.horizontal",
                "inventory_hud_next.layout.vertical",
            ],
            0,
        ));
        let _ = r.categorize_setting("inv_layout", cat_inv);

        let _ = r.register_setting(SettingSpec::toggle(
            "inv_mini",
            "inventory_hud_next.setting.inv_mini",
            false,
        ));
        let _ = r.categorize_setting("inv_mini", cat_inv);

        let _ = r.register_setting(SettingSpec::choice(
            "inv_position",
            "inventory_hud_next.setting.inv_position",
            [
                "inventory_hud_next.pos.bottom_left",
                "inventory_hud_next.pos.bottom_right",
                "inventory_hud_next.pos.top_center",
                "inventory_hud_next.pos.top_left",
                "inventory_hud_next.pos.top_right",
            ],
            0,
        ));
        let _ = r.categorize_setting("inv_position", cat_inv);

        let _ = r.register_setting(SettingSpec::range(
            "inv_alpha",
            "inventory_hud_next.setting.inv_alpha",
            0.0,
            100.0,
            5.0,
            55.0,
        ));
        let _ = r.categorize_setting("inv_alpha", cat_inv);

        let _ = r.register_setting(SettingSpec::range(
            "inv_offset_x",
            "inventory_hud_next.setting.inv_offset_x",
            -200.0,
            200.0,
            4.0,
            0.0,
        ));
        let _ = r.categorize_setting("inv_offset_x", cat_inv);

        let _ = r.register_setting(SettingSpec::range(
            "inv_offset_y",
            "inventory_hud_next.setting.inv_offset_y",
            -200.0,
            200.0,
            4.0,
            0.0,
        ));
        let _ = r.categorize_setting("inv_offset_y", cat_inv);

        // Potions HUD
        let _ = r.register_setting(SettingSpec::toggle(
            "potions_enabled",
            "inventory_hud_next.setting.potions_enabled",
            true,
        ));
        let _ = r.categorize_setting("potions_enabled", cat_potions);

        let _ = r.register_setting(SettingSpec::choice(
            "potions_layout",
            "inventory_hud_next.setting.potions_layout",
            [
                "inventory_hud_next.layout.vertical",
                "inventory_hud_next.layout.horizontal",
            ],
            0,
        ));
        let _ = r.categorize_setting("potions_layout", cat_potions);

        let _ = r.register_setting(SettingSpec::choice(
            "potions_position",
            "inventory_hud_next.setting.potions_position",
            [
                "inventory_hud_next.pos.top_left",
                "inventory_hud_next.pos.top_right",
                "inventory_hud_next.pos.bottom_left",
                "inventory_hud_next.pos.bottom_right",
            ],
            0,
        ));
        let _ = r.categorize_setting("potions_position", cat_potions);

        let _ = r.register_setting(SettingSpec::toggle(
            "potions_names",
            "inventory_hud_next.setting.potions_names",
            true,
        ));
        let _ = r.categorize_setting("potions_names", cat_potions);

        let _ = r.register_setting(SettingSpec::range(
            "potions_alpha",
            "inventory_hud_next.setting.potions_alpha",
            0.0,
            100.0,
            5.0,
            55.0,
        ));
        let _ = r.categorize_setting("potions_alpha", cat_potions);
    }

    fn register_keys(r: &mut dyn Registrar) {
        let cat = "inventory_hud_next.key.category";
        r.register_key_mapping(
            KeyRegistration::new(KEY_TOGGLE_INV, "key.keyboard.o")
                .label("inventory_hud_next.key.toggle_inventory")
                .category(cat),
        );
        r.register_key_mapping(
            KeyRegistration::new(KEY_TOGGLE_ARMOR, "key.keyboard.i")
                .label("inventory_hud_next.key.toggle_armor")
                .category(cat),
        );
        r.register_key_mapping(
            KeyRegistration::new(KEY_TOGGLE_POTIONS, "key.keyboard.u")
                .label("inventory_hud_next.key.toggle_potions")
                .category(cat),
        );
    }

    fn draw_armor_hud(
        host: &dyn ClientHost,
        draw: &mut dyn DrawContext,
        living: Option<LivingRef>,
        inv: Option<&[Option<ItemStack>]>,
        screen_w: f32,
        screen_h: f32,
    ) {
        let mode = host.setting_choice("armor_mode").unwrap_or(0);
        let layout = host.setting_choice("armor_layout").unwrap_or(0);
        let show_empty = host.setting_bool("show_empty_slots").unwrap_or(true);
        let show_arrows = host.setting_bool("show_arrow_count").unwrap_or(true);
        let show_item_count = host.setting_bool("show_item_count").unwrap_or(true);

        let stacks = collect_equipment(host, living);
        let offhand_ref = stacks
            .iter()
            .find(|(s, _)| *s == EquipmentSlot::OffHand)
            .map(|(_, st)| st);

        let mut entries = Vec::with_capacity(6);
        for (slot, stack) in &stacks {
            let max_damage = host.max_damage(stack.item()).unwrap_or(0);
            if max_damage > 0 {
                let damage = stack.damage();
                let remaining = max_damage.saturating_sub(damage);
                let (mut label, color) = format_durability(remaining, max_damage, damage, mode);
                if show_arrows
                    && matches!(slot, EquipmentSlot::MainHand | EquipmentSlot::OffHand)
                    && let Some(inv_slots) = inv
                    && is_bow_or_crossbow(&stack.item().id(host))
                {
                    let arrows = count_arrows(host, inv_slots, offhand_ref);
                    label = format!("{label} ({arrows})");
                }
                entries.push(HudEntry {
                    slot: *slot,
                    stack: stack.clone(),
                    label,
                    color,
                });
            } else if show_item_count
                && matches!(slot, EquipmentSlot::MainHand | EquipmentSlot::OffHand)
                && stack.count() > 0
            {
                let total = match inv {
                    Some(inv_slots) => count_matching_item(stack.item(), inv_slots, offhand_ref),
                    None => stack.count(),
                };
                if total > 0 {
                    entries.push(HudEntry {
                        slot: *slot,
                        stack: stack.clone(),
                        label: format!("{total}"),
                        color: WHITE,
                    });
                }
            }
        }

        let empty_slots_count = if show_empty {
            inv.map(|slots| {
                slots
                    .iter()
                    .filter(|s| s.as_ref().is_none_or(|st| is_empty_stack(host, st)))
                    .count() as u32
            })
        } else {
            None
        };
        let empty_icon = if empty_slots_count.is_some() {
            empty_slots_icon(host)
        } else {
            None
        };

        let icon_size = 16.0_f32;
        let row_h = 18.0_f32;

        if layout == 0 {
            // Around Hotbar (Inventory HUD+ default) with dynamic column sizing
            let hotbar_right = screen_w * 0.5 + 91.0;

            let y_top = (screen_h - 22.0 - row_h * 3.0).max(4.0);
            let y_mid = (screen_h - 22.0 - row_h * 2.0).max(4.0);
            let y_bot = (screen_h - 22.0 - row_h).max(4.0);
            let y_bar = (screen_h - 19.0).max(4.0);

            let mut max_left_w = 0.0_f32;
            let mut max_right_w = 0.0_f32;
            for entry in &entries {
                let w = draw.text_width(&entry.label);
                match entry.slot {
                    EquipmentSlot::MainHand | EquipmentSlot::Head | EquipmentSlot::Chest => {
                        max_left_w = max_left_w.max(w);
                    }
                    EquipmentSlot::OffHand | EquipmentSlot::Legs | EquipmentSlot::Feet => {
                        max_right_w = max_right_w.max(w);
                    }
                    _ => {}
                }
            }
            if let Some(empty) = empty_slots_count {
                max_right_w = max_right_w.max(draw.text_width(&format!("{empty}")));
            }

            let (left_icon_x, left_text_x, right_icon_x) =
                compute_hotbar_columns(screen_w, icon_size, max_left_w, max_right_w);

            for entry in &entries {
                match entry.slot {
                    EquipmentSlot::MainHand => {
                        let _ = draw.item_stack(&entry.stack, [left_icon_x, y_top], icon_size);
                        draw.text(&entry.label, [left_text_x, y_top + 4.0], entry.color, true);
                    }
                    EquipmentSlot::Head => {
                        let _ = draw.item_stack(&entry.stack, [left_icon_x, y_mid], icon_size);
                        draw.text(&entry.label, [left_text_x, y_mid + 4.0], entry.color, true);
                    }
                    EquipmentSlot::Chest => {
                        let _ = draw.item_stack(&entry.stack, [left_icon_x, y_bot], icon_size);
                        draw.text(&entry.label, [left_text_x, y_bot + 4.0], entry.color, true);
                    }
                    EquipmentSlot::OffHand => {
                        let text_w = draw.text_width(&entry.label);
                        let text_x = (right_icon_x - text_w - 3.0).max(hotbar_right + 2.0);
                        draw.text(&entry.label, [text_x, y_top + 4.0], entry.color, true);
                        let _ = draw.item_stack(&entry.stack, [right_icon_x, y_top], icon_size);
                    }
                    EquipmentSlot::Legs => {
                        let text_w = draw.text_width(&entry.label);
                        let text_x = (right_icon_x - text_w - 3.0).max(hotbar_right + 2.0);
                        draw.text(&entry.label, [text_x, y_mid + 4.0], entry.color, true);
                        let _ = draw.item_stack(&entry.stack, [right_icon_x, y_mid], icon_size);
                    }
                    EquipmentSlot::Feet => {
                        let text_w = draw.text_width(&entry.label);
                        let text_x = (right_icon_x - text_w - 3.0).max(hotbar_right + 2.0);
                        draw.text(&entry.label, [text_x, y_bot + 4.0], entry.color, true);
                        let _ = draw.item_stack(&entry.stack, [right_icon_x, y_bot], icon_size);
                    }
                    _ => {}
                }
            }

            if let Some(empty) = empty_slots_count {
                let label = format!("{empty}");
                let text_w = draw.text_width(&label);
                let text_x = (right_icon_x - text_w - 3.0).max(hotbar_right + 2.0);
                let color = if empty == 0 {
                    RED
                } else if empty <= 4 {
                    ORANGE
                } else {
                    WHITE
                };
                draw.text(&label, [text_x, y_bar + 4.0], color, true);
                if let Some(icon) = &empty_icon {
                    let _ = draw.item_stack(icon, [right_icon_x, y_bar], icon_size);
                }
            }
            return;
        }

        // Corner list layouts: 1=Bottom-Right, 2=Top-Left, 3=Top-Right, 4=Bottom-Left
        let total_rows = entries.len() + usize::from(empty_slots_count.is_some());
        if total_rows == 0 {
            return;
        }
        let align_right = matches!(layout, 1 | 3);
        let align_bottom = matches!(layout, 1 | 4);
        let list_h = (total_rows as f32) * row_h;
        let start_y = if align_bottom {
            (screen_h - 4.0 - list_h).max(4.0)
        } else {
            4.0
        };

        let mut row_idx = 0usize;
        for entry in &entries {
            let y = start_y + (row_idx as f32) * row_h;
            if align_right {
                let icon_x = (screen_w - icon_size - 4.0).max(4.0);
                let text_w = draw.text_width(&entry.label);
                let text_x = (icon_x - text_w - 4.0).max(4.0);
                let _ = draw.item_stack(&entry.stack, [icon_x, y], icon_size);
                draw.text(&entry.label, [text_x, y + 4.0], entry.color, true);
            } else {
                let icon_x = 4.0;
                let text_x = icon_x + icon_size + 4.0;
                let _ = draw.item_stack(&entry.stack, [icon_x, y], icon_size);
                draw.text(&entry.label, [text_x, y + 4.0], entry.color, true);
            }
            row_idx += 1;
        }

        if let Some(empty) = empty_slots_count {
            let y = start_y + (row_idx as f32) * row_h;
            let label = format!("{empty}");
            let color = if empty == 0 {
                RED
            } else if empty <= 4 {
                ORANGE
            } else {
                WHITE
            };
            if align_right {
                let icon_x = (screen_w - icon_size - 4.0).max(4.0);
                let text_w = draw.text_width(&label);
                let text_x = (icon_x - text_w - 4.0).max(4.0);
                if let Some(icon) = &empty_icon {
                    let _ = draw.item_stack(icon, [icon_x, y], icon_size);
                }
                draw.text(&label, [text_x, y + 4.0], color, true);
            } else {
                let icon_x = 4.0;
                let text_x = icon_x + icon_size + 4.0;
                if let Some(icon) = &empty_icon {
                    let _ = draw.item_stack(icon, [icon_x, y], icon_size);
                }
                draw.text(&label, [text_x, y + 4.0], color, true);
            }
        }
    }

    fn draw_inventory_hud(
        host: &dyn ClientHost,
        draw: &mut dyn DrawContext,
        inv: &[Option<ItemStack>],
        screen_w: f32,
        screen_h: f32,
    ) {
        if inv.len() < 36 {
            return;
        }
        let vertical = host.setting_choice("inv_layout").unwrap_or(0) == 1;
        let mini = host.setting_bool("inv_mini").unwrap_or(false);
        let pos = host.setting_choice("inv_position").unwrap_or(0);
        let alpha_pct = host.setting_f64("inv_alpha").unwrap_or(55.0);
        let offset_x = host.setting_f64("inv_offset_x").unwrap_or(0.0) as f32;
        let offset_y = host.setting_f64("inv_offset_y").unwrap_or(0.0) as f32;

        let (cols, rows) = if vertical { (3usize, 9usize) } else { (9usize, 3usize) };
        let cell = if mini { 14.0_f32 } else { 18.0_f32 };
        let icon_size = if mini { 12.0_f32 } else { 16.0_f32 };
        let pad = 3.0_f32;
        let panel_w = (cols as f32) * cell + pad * 2.0;
        let panel_h = (rows as f32) * cell + pad * 2.0;

        let margin = 6.0_f32;
        let (base_x, base_y) = match pos {
            1 => (screen_w - panel_w - margin, screen_h - panel_h - margin), // Bottom-Right
            2 => ((screen_w - panel_w) * 0.5, margin),                       // Top-Center
            3 => (margin, margin),                                           // Top-Left
            4 => (screen_w - panel_w - margin, margin),                      // Top-Right
            _ => (margin, screen_h - panel_h - margin),                      // Bottom-Left
        };
        let x0 = (base_x + offset_x).clamp(2.0, (screen_w - panel_w - 2.0).max(2.0));
        let y0 = (base_y + offset_y).clamp(2.0, (screen_h - panel_h - 2.0).max(2.0));

        if alpha_pct > 0.0 {
            let bg = with_alpha(0x141418, alpha_pct);
            let border = with_alpha(0x606070, (alpha_pct + 20.0).min(100.0));
            let cell_bg = with_alpha(0x2A2A32, (alpha_pct * 0.85).min(100.0));

            draw.fill([x0, y0, panel_w, panel_h], bg);
            draw.fill([x0, y0, panel_w, 1.0], border);
            draw.fill([x0, y0 + panel_h - 1.0, panel_w, 1.0], border);
            draw.fill([x0, y0, 1.0, panel_h], border);
            draw.fill([x0 + panel_w - 1.0, y0, 1.0, panel_h], border);

            for r in 0..rows {
                for c in 0..cols {
                    let sx = x0 + pad + (c as f32) * cell + 1.0;
                    let sy = y0 + pad + (r as f32) * cell + 1.0;
                    draw.fill([sx, sy, cell - 2.0, cell - 2.0], cell_bg);
                }
            }
        }

        let count_scale = if mini { 0.65_f32 } else { 0.75_f32 };
        for (i, slot) in inv[9..36].iter().enumerate() {
            let Some(stack) = slot else {
                continue;
            };
            if is_empty_stack(host, stack) {
                continue;
            }
            let (col, row) = if vertical {
                (i / 9, i % 9)
            } else {
                (i % 9, i / 9)
            };
            let cell_x = x0 + pad + (col as f32) * cell;
            let cell_y = y0 + pad + (row as f32) * cell;
            let icon_pad = (cell - icon_size) * 0.5;
            let _ = draw.item_stack(stack, [cell_x + icon_pad, cell_y + icon_pad], icon_size);

            let count = stack.count();
            if count > 1 {
                let text = format!("{count}");
                let tw = draw.text_width(&text) * count_scale;
                let tx = cell_x + cell - tw - 1.0;
                let ty = cell_y + cell - 8.0 * count_scale - 1.0;
                draw.text_scaled(&text, [tx, ty], WHITE, true, count_scale);
            }
        }
    }

    fn draw_potions_hud(
        host: &dyn ClientHost,
        draw: &mut dyn DrawContext,
        effects: &[ActiveEffect],
        screen_w: f32,
        screen_h: f32,
    ) {
        let visible: Vec<&ActiveEffect> = effects.iter().filter(|e| e.show_icon).collect();
        if visible.is_empty() {
            return;
        }

        let horizontal = host.setting_choice("potions_layout").unwrap_or(0) == 1;
        let pos = host.setting_choice("potions_position").unwrap_or(0);
        let show_names = host.setting_bool("potions_names").unwrap_or(true);
        let alpha_pct = host.setting_f64("potions_alpha").unwrap_or(55.0);

        let bg = with_alpha(0x141418, alpha_pct);
        let border = with_alpha(0x606070, (alpha_pct + 20.0).min(100.0));
        let margin = 6.0_f32;

        if horizontal {
            let tile_w = 30.0_f32;
            let tile_h = 30.0_f32;
            let gap = 3.0_f32;
            let total_w = (visible.len() as f32) * (tile_w + gap) - gap;
            let start_x = match pos {
                1 | 3 => (screen_w - margin - total_w).max(margin),
                _ => margin,
            };
            let y = match pos {
                2 | 3 => (screen_h - margin - tile_h).max(margin),
                _ => margin,
            };

            for (idx, eff) in visible.iter().enumerate() {
                let x = start_x + (idx as f32) * (tile_w + gap);
                if alpha_pct > 0.0 {
                    draw.fill([x, y, tile_w, tile_h], bg);
                    draw.fill([x, y, tile_w, 1.0], border);
                    draw.fill([x, y + tile_h - 1.0, tile_w, 1.0], border);
                    draw.fill([x, y, 1.0, tile_h], border);
                    draw.fill([x + tile_w - 1.0, y, 1.0, tile_h], border);
                }

                let full_id = eff.id.id(host);
                let (ns, path) = full_id.split_once(':').unwrap_or(("minecraft", &full_id));
                let sprite = if ns == "minecraft" {
                    format!("mob_effect/{path}")
                } else {
                    format!("{ns}:mob_effect/{path}")
                };
                let drawn = draw.sprite(
                    &sprite,
                    [0.0, 0.0, 18.0, 18.0],
                    [x + 7.0, y + 2.0, 16.0, 16.0],
                    None,
                );
                if !drawn {
                    let initial = path.chars().next().unwrap_or('?').to_uppercase().to_string();
                    draw.text(&initial, [x + 12.0, y + 6.0], AQUA, true);
                }

                if eff.amplifier > 0 {
                    let lvl = roman_numeral(eff.amplifier.saturating_add(1));
                    let lw = draw.text_width(&lvl) * 0.7;
                    draw.text_scaled(&lvl, [x + tile_w - lw - 2.0, y + 2.0], WHITE, true, 0.7);
                }

                let (time_str, time_color) = format_duration(eff.duration);
                let tw = draw.text_width(&time_str) * 0.75;
                draw.text_scaled(
                    &time_str,
                    [x + (tile_w - tw) * 0.5, y + 20.0],
                    time_color,
                    true,
                    0.75,
                );
            }
            return;
        }

        // Vertical list
        let row_h = 22.0_f32;
        let gap = 2.0_f32;
        let text_scale = 0.85_f32;
        let mut prepared = Vec::with_capacity(visible.len());
        let mut max_w = 56.0_f32;

        for eff in &visible {
            let full_id = eff.id.id(host);
            let (ns, path) = full_id.split_once(':').unwrap_or(("minecraft", &full_id));
            let sprite = if ns == "minecraft" {
                format!("mob_effect/{path}")
            } else {
                format!("{ns}:mob_effect/{path}")
            };
            let base_name = host
                .translate(&format!("effect.{ns}.{path}"))
                .unwrap_or_else(|| humanize_id_path(path));
            let title = if eff.amplifier > 0 {
                format!(
                    "{base_name} {}",
                    roman_numeral(eff.amplifier.saturating_add(1))
                )
            } else {
                base_name
            };
            let (time_str, time_color) = format_duration(eff.duration);
            let text_w = if show_names {
                draw.text_width(&title).max(draw.text_width(&time_str)) * text_scale
            } else {
                draw.text_width(&time_str)
            };
            let card_w = 24.0 + text_w + 6.0;
            if card_w > max_w {
                max_w = card_w;
            }
            prepared.push((sprite, path.to_owned(), title, time_str, time_color));
        }

        let total_h = (prepared.len() as f32) * (row_h + gap) - gap;
        let x = match pos {
            1 | 3 => (screen_w - margin - max_w).max(margin),
            _ => margin,
        };
        let start_y = match pos {
            2 | 3 => (screen_h - margin - total_h).max(margin),
            _ => margin,
        };

        for (idx, (sprite, path, title, time_str, time_color)) in prepared.iter().enumerate() {
            let y = start_y + (idx as f32) * (row_h + gap);
            if alpha_pct > 0.0 {
                draw.fill([x, y, max_w, row_h], bg);
                draw.fill([x, y, max_w, 1.0], border);
                draw.fill([x, y + row_h - 1.0, max_w, 1.0], border);
                draw.fill([x, y, 1.0, row_h], border);
                draw.fill([x + max_w - 1.0, y, 1.0, row_h], border);
            }

            let drawn = draw.sprite(
                sprite,
                [0.0, 0.0, 18.0, 18.0],
                [x + 3.0, y + 3.0, 16.0, 16.0],
                None,
            );
            if !drawn {
                let initial = path.chars().next().unwrap_or('?').to_uppercase().to_string();
                draw.text(&initial, [x + 8.0, y + 7.0], AQUA, true);
            }

            if show_names {
                draw.text_scaled(title, [x + 23.0, y + 3.0], LIGHT_GRAY, true, text_scale);
                draw.text_scaled(time_str, [x + 23.0, y + 12.0], *time_color, true, text_scale);
            } else {
                draw.text(time_str, [x + 23.0, y + 7.0], *time_color, true);
            }
        }
    }
}

#[mod_api::horizon_mod]
impl Hooks for InventoryHudNextMod {
    fn register(&self, r: &mut dyn Registrar, _cx: &RegistrationContext) {
        Self::register_settings(r);
        Self::register_keys(r);
    }

    fn client_tick_post(&self, host: &mut dyn ClientHost, _event: &mut ClientTickPostEvent) {
        let playing = host.playing();
        let inv_clicked = host.consume_click(MOD_ID, KEY_TOGGLE_INV);
        let armor_clicked = host.consume_click(MOD_ID, KEY_TOGGLE_ARMOR);
        let potions_clicked = host.consume_click(MOD_ID, KEY_TOGGLE_POTIONS);
        if !playing {
            return;
        }
        if inv_clicked {
            self.flip_inventory.fetch_xor(true, Ordering::Relaxed);
        }
        if armor_clicked {
            self.flip_armor.fetch_xor(true, Ordering::Relaxed);
        }
        if potions_clicked {
            self.flip_potions.fetch_xor(true, Ordering::Relaxed);
        }
    }

    fn render_gui_post(&self, host: &dyn ClientHost, event: &mut RenderGuiPostEvent<'_>) {
        if !host.setting_bool("enabled").unwrap_or(true) {
            return;
        }
        if host.setting_bool("hide_in_f3").unwrap_or(true) && host.debug_overlay_visible() {
            return;
        }

        let [screen_w, screen_h] = event.draw.size();
        if !screen_w.is_finite() || !screen_h.is_finite() || screen_w <= 0.0 || screen_h <= 0.0 {
            return;
        }

        let living = get_living(host);
        let inv = host.local_inventory();

        let armor_on =
            host.setting_bool("armor_enabled").unwrap_or(true) ^ self.flip_armor.load(Ordering::Relaxed);
        let inv_on =
            host.setting_bool("inv_enabled").unwrap_or(true) ^ self.flip_inventory.load(Ordering::Relaxed);
        let potions_on = host.setting_bool("potions_enabled").unwrap_or(true)
            ^ self.flip_potions.load(Ordering::Relaxed);

        if armor_on {
            Self::draw_armor_hud(
                host,
                event.draw,
                living,
                inv.as_deref(),
                screen_w,
                screen_h,
            );
        }

        if inv_on
            && let Some(inv_slots) = inv.as_deref()
        {
            Self::draw_inventory_hud(host, event.draw, inv_slots, screen_w, screen_h);
        }

        if potions_on
            && let Some(living_ref) = living
            && let Some(effects) = living_ref.effects(host)
        {
            Self::draw_potions_hud(host, event.draw, &effects, screen_w, screen_h);
        }
    }
}

#[cfg(test)]
mod tests {
    use super::{
        AQUA, GREEN, ORANGE, RED, WHITE, compute_hotbar_columns, durability_color,
        durability_percent, format_durability, format_duration, humanize_id_path, roman_numeral,
        with_alpha,
    };

    #[test]
    fn formats_durability_and_colors() {
        assert_eq!(durability_color(100), GREEN);
        assert_eq!(durability_color(74), WHITE);
        assert_eq!(durability_color(23), ORANGE);
        assert_eq!(durability_color(9), RED);
        assert_eq!(durability_percent(1, 1000), 1);
        assert_eq!(durability_percent(0, 1000), 0);
        // Large modded durability must not overflow u32 multiplication
        assert_eq!(durability_percent(u32::MAX / 2, u32::MAX), 50);
        assert_eq!(durability_percent(u32::MAX, u32::MAX), 100);
        assert_eq!(format_durability(400, 500, 100, 0).0, "80%");
        assert_eq!(format_durability(400, 500, 100, 1).0, "400");
        assert_eq!(format_durability(400, 500, 100, 2).0, "-100");
        assert_eq!(format_durability(400, 500, 100, 3).0, "400/500");
    }

    #[test]
    fn formats_potion_timers_and_names() {
        assert_eq!(format_duration(-1), ("∞".to_owned(), AQUA));
        assert_eq!(format_duration(0), ("0:00".to_owned(), RED));
        assert_eq!(format_duration(1), ("0:01".to_owned(), RED));
        assert_eq!(format_duration(20 * 8), ("0:08".to_owned(), RED));
        assert_eq!(format_duration(20 * 15), ("0:15".to_owned(), ORANGE));
        assert_eq!(format_duration(20 * 125), ("2:05".to_owned(), WHITE));
        assert_eq!(format_duration(20 * 3900), ("1h05".to_owned(), WHITE));
        assert_eq!(roman_numeral(2), "II");
        assert_eq!(roman_numeral(5), "V");
        assert_eq!(roman_numeral(i32::MAX), format!("{}", i32::MAX));
        assert_eq!(humanize_id_path("fire_resistance"), "Fire Resistance");
        assert_eq!(with_alpha(0x141418, 50.0) >> 24, 128);
        assert_eq!(with_alpha(0x141418, f64::NAN) >> 24, 0);
    }

    #[test]
    fn hotbar_columns_never_overlap_hotbar_for_long_labels() {
        let screen_w = 640.0;
        let hotbar_left = screen_w * 0.5 - 91.0; // 229.0
        let hotbar_right = screen_w * 0.5 + 91.0; // 411.0
        // Long fraction / bow+arrows labels (~54px wide)
        let (left_icon_x, left_text_x, right_icon_x) =
            compute_hotbar_columns(screen_w, 16.0, 54.0, 54.0);
        assert!(left_icon_x >= 4.0);
        assert!(left_text_x + 54.0 <= hotbar_left);
        assert!(right_icon_x - 54.0 - 3.0 >= hotbar_right);
        assert!(right_icon_x + 16.0 <= screen_w - 4.0);
    }
}
