There is currently no frontend interface for adding/changing the navigation menu items.

Navigation menu items are stored in the `nav` table in the database.  To add a new menu item, you need to enter the following information:

- `menu`: The menu you'd like to place your item in.  Currently, can only be `left`, `left-sub`, or `top-main-sub` (the dropdown menu in the upper right-hand corner of the screen).
- `page`: The url, relative to the site root, of the link.  Use `#` if you don't want it to link to anything.
- `name`: The name of the menu item.  Can be simple text, or use a placeholder (e.g. `#USERNAME#` to render dynamic content).
- `position`: The relative position of the menu item in the menu.  These numbers do not necessarily need to be consecutive.
- `class-name`: A unique identifier for this menu item, that UF will use to reference in formatting.  Is also used by the `renderMenu` function to determine which menu item is currently active.
- `icon`: The icon class for this menu item.  Can be any CSS icon class, e.g. from FontAwesome.
- `parent_id`: The id of the parent menu item.  For top-level menu items, set this to `0`.

__Once you add a new menu item, you must associate it with one or more groups__.  You need to tell UF which groups will see your new menu item.  To do this, add an entry to `nav_group_matches`.  Specify the `menu_id` of the new menu item (from the `id` column of the `nav` table), along with the `group_id` of the group you'd like to associate with this menu item.  You can associate the same menu item with more than one group.