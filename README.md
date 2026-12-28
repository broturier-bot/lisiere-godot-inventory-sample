# Godot 4 inventory with drag and drop · Lisière

[Français](#français) · [Stack overflow example](#what-happens-when-an-item-stack-is-full)

A small, editable inventory for a cozy Godot prototype. **Six slots, three item types and one coherent Sage theme.** Open the project, try the stack rules, then adapt the source to your game.

**Created with the assistance of generative AI:** artwork, code and documentation. This is a source-available sample under the included custom license; it is not presented as an open-source/MIT project.

![Illustrated drag and drop using the six-slot sample’s tested inventory states](inventory-demo.gif)

*Illustrated replay of moves and swaps checked in Godot 4.8 on Linux.*

**[Download the free Godot project (.zip)](https://github.com/broturier-bot/lisiere-godot-inventory-sample/raw/refs/heads/main/lisiere-ui-sample.zip)** · [Integration guide](https://lisiere-ui.alphoe.chatgpt.site/go/github/guide) · [Compare the free project and the $9 kit](https://lisiere-ui.alphoe.chatgpt.site/go/github/inventory)

Looking for artwork? [Get 24 free drawings in PNG and SVG with Godot textures](https://lisiere-ui.alphoe.chatgpt.site/go/github/art). This is a separate download.

No payment, email signup, plugin or online service is required to run the source sample. The source project makes no network calls.

## Try it in two minutes

1. Download and extract the [free ZIP](lisiere-ui-sample.zip) (on GitHub, choose **Download raw file**). Alternatively, use **Code → Download ZIP** for the browsable Godot source; the graphics-only files are in the included sample ZIP.
2. In the standard **Godot 4.6.1** editor, import `godot/project.godot` and wait for the SVG imports.
3. Press **F5**. Drag an item into an empty slot to move it, onto the same item to merge, or onto a different item to swap.
4. Click **Gather 3 apples**. An apple stack holds at most 20; extra apples use available slots. When there is no room, the status tells you how many were accepted.
5. Select a slot to inspect its details. **Reset sample** restores the initial state. Tab + Enter also selects controls.

Initial development checks used Godot 4.6.1 on Linux. Godot 4.8 on Linux also passed headless tests for the sample scene, moves, swaps, stack overflow and reset. The tests call the drop handlers directly. Test this free source on your target setup before buying anything. Other engine versions, operating systems, touch/gamepad and web persistence are not certified.

## What happens when an item stack is full?

Press **Reset sample**, then **Gather 3 apples** twice. The first click takes the stack from 16 to 19. On the second click, one apple fills that stack and two go into a new slot.

There is a second case worth testing. What if the bag has only one slot? Paste this into the body of `_ready()` in a new scene script inside the sample project:

```gdscript
var inventory_model = preload("res://lisiere/inventory.gd")
var pocket = inventory_model.new({"apple": {"max_stack": 20}}, 1)
pocket.add_item("apple", 19)
var picked_up = pocket.add_item("apple", 3)
print(pocket.count("apple"))  # 20
print(3 - picked_up)          # 2 apples left to collect
```

[The model](godot/lisiere/inventory.gd) returns the number accepted. Subtract only that amount from the pickup in your scene. Removing the whole pickup would cost the player two apples.

## What is included

| Included here | What it does |
| --- | --- |
| `godot/project.godot` and `demo.gd` | Six-slot demo with three item types, add/reset and selection details |
| `godot/lisiere/inventory.gd` | Inventory rules: quantities, limits, adding, moving, merging and swapping |
| `godot/lisiere/inventory_view.gd` and `slot_button.gd` | Native Godot controls, separated from the inventory model |
| `godot/lisiere/items.json` and `theme.gd` | Editable item definitions and the Sage style |
| `sage/` in the sample ZIP | 8 icon designs + 4 UI graphics, as 12 SVGs and 36 PNGs at 1×/2×/4× |

The graphics-only sample is separate from the three icons used by the Godot demo. Size variants are not counted as extra designs.

## When the full starter is useful

The free sample is usable on its own. If the style and source fit your project, **[Inventory Starter is US$9 once, before applicable tax](https://lisiere-ui.alphoe.chatgpt.site/go/github/inventory)**.

The paid pack adds a 12-slot satchel + 8-slot chest demo, one/all transfer buttons, local JSON save/load, eight demo items, three editable native themes, minimal integration and garden-delivery examples, an offline HTML/JS companion, EN/FR guides and 48 icons and 24 UI elements. **The US$9 kit does not include the separate 1,500 drawings.** The garden example is included in the paid source only.

This is a starting point for developers with basic GDScript knowledge. It does not include a complete game, crafting, equipment, multiplayer, custom integration or promised future updates. The garden has no world persistence or physics framework.

## Art for the rest of your game

Try the [24 free drawings](https://lisiere-ui.alphoe.chatgpt.site/go/github/art) in a scene first. The six optional themes cost US$7 each before tax.

| What you’re building | Drawings to explore |
| --- | --- |
| A forest journal or recipe book | [Nature](https://lisiere-ui.alphoe.chatgpt.site/go/github/nature) · [Food & Everyday Life](https://lisiere-ui.alphoe.chatgpt.site/go/github/home) |
| A quest log or a lab interface | [Fantasy & Adventure](https://lisiere-ui.alphoe.chatgpt.site/go/github/adventure) · [Science & Technology](https://lisiere-ui.alphoe.chatgpt.site/go/github/science) |
| A project board or an activity sheet | [Create & Organize](https://lisiere-ui.alphoe.chatgpt.site/go/github/work) · [Play & Learn](https://lisiere-ui.alphoe.chatgpt.site/go/github/play) |

[Compare all offers](https://lisiere-ui.alphoe.chatgpt.site/go/github/offers) · [1,500 drawings for US$29](https://lisiere-ui.alphoe.chatgpt.site/go/github/complete) · [Art + inventory kit for US$35](https://lisiere-ui.alphoe.chatgpt.site/go/github/studio). Prices before tax. The inventory kit alone includes its own graphics, separate from the 1,500 drawings.

Campaign links count requests by day and destination. The free project ZIP is a direct download.

## License and feedback

Read [LICENSE.txt](LICENSE.txt). Use and modification in finished personal or commercial projects are allowed, with optional attribution. Standalone redistribution or resale as a source/asset pack is restricted. No exclusivity or copyright-protectability guarantee is made. The ZIP here includes clarified product descriptions under the same license.

If you encounter a reproducible sample problem, open an issue in this repository with your Godot version, operating system, steps and expected/actual behavior. Do not include private purchase links or payment details. [Purchase/download help](https://lisiere-ui.onrender.com/help) is available separately. Feedback is welcome; future features and updates are not promised.

## Français

Échantillon gratuit : 6 emplacements, 3 types d’objets et le thème Sage. Extraire le ZIP, importer `godot/project.godot` dans Godot 4.6.1 puis lancer F5. Déplacer, fusionner ou échanger les objets par glisser-déposer. Cet échantillon ne contient ni coffre, ni sauvegarde, ni jardin. Les fichiers sont utilisables dans vos projets finis selon la licence fournie. Visuels, code et documentation créés avec l’assistance de l’IA. Le kit à 9 $ comprend 48 icônes et 24 éléments d’interface. Les 1 500 dessins sont vendus séparément ou inclus dans Studio.

**[Télécharger le projet gratuit](https://github.com/broturier-bot/lisiere-godot-inventory-sample/raw/refs/heads/main/lisiere-ui-sample.zip)** · [Voir le kit avec coffre et sauvegarde JSON à 9 $ US avant taxes](https://lisiere-ui.alphoe.chatgpt.site/go/github/inventory/fr)

**Essaie deux clics sur « Gather 3 apples » après « Reset sample ».** Tu pars de 16 pommes. Au premier clic, tu en as 19. Au second, la pile atteint sa limite de 20 et les deux pommes restantes passent dans une autre case. Si le sac est plein, `add_item` renvoie la quantité acceptée. Tu peux ainsi laisser le reste au sol.

Pour illustrer ton jeu, [24 dessins gratuits en PNG et SVG avec textures Godot](https://lisiere-ui.alphoe.chatgpt.site/go/github/art/fr) sont disponibles séparément.

[Comparer les neuf offres](https://lisiere-ui.alphoe.chatgpt.site/go/github/offers/fr) · [Guide EN/FR](https://lisiere-ui.onrender.com/guide) · [All icons](https://lisiere-ui.onrender.com/catalog) · [AI provenance](https://lisiere-ui.onrender.com/about-ai)
