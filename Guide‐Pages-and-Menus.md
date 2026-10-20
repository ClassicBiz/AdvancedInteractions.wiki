# Pages and menus

One hologram can hold a lot by splitting it into **pages** (like a book) and **menus** (pop-up screens a button opens). Each player flips through them on their own; one player changing page doesn't change it for anyone else.

## Pages

1. Open the editor (look at the hologram, press **H**) and go to the **Pages** tab.
2. Add a page and give it a title. You can reorder pages, rename them and lock them there.
3. Back on **Design**, pick which page you're editing at the top of the inspector, then add elements as usual.

**Add page buttons:** make two buttons with these actions (or pick them under **On click**):

- `advholo:page_prev`: Previous page
- `advholo:page_next`: Next page

Show the page number with text like `Page {holo.page}/{holo.pages}` or `{holo.page.title}`.

**Lock a page** to staff or VIPs on the **Pages** tab, or with `/aholo <name> page lock <page> perm <permission>`. Players who can't open a locked page skip past it, and it doesn't count in `{holo.pages}`.

## Menus

A menu replaces the page content for that one player until they close it. Use it for shop screens, settings and info pop-ups.

1. On the **Menus** tab, add a menu, e.g. `shop`.
2. Select it as the editing target on **Design** and add its elements.
3. Add a button on a page that opens it: `advholo:menu_open?name=shop`
4. Inside the menu, add a close button: `advholo:menu_close`

`advholo:menu_toggle?name=shop` opens it, or closes it if it's already open.

## Commands

| | |
|---|---|
| `/aholo <name> page add <page> <title>` | Add a page |
| `/aholo <name> page edit <page>` | Edit commands now apply to that page |
| `/aholo <name> menu add <name>` / `menu edit <name>` | Add / edit a menu |

**See it in action:** `/aholo spawndemo` has 12 pages and a menu.
