Updated API in UNA - Pages. It allows to display pages which are built from studio. The main difference is that old system had column based pages, but the new one has layout based pages.

The new system has the following main features:

* **Layouts** - page can have any structure, not just columns.
* **SEO** - page can have own SEO options, like meta tags and meta keywords, as well as instructions for search bots.
* **Cache** - page can be cached on the server.
* **Access control** - page access can be controlled using member levels.

### **Creating the Page object**

**1.** Add record to `sys_objects_page` table:

* **object** - name of the page object, in the format: vendor prefix, underscore, module prefix, underscore, internal identifier or nothing; for example: `bx_profiles_view` - profile view page.
* **title** - name to display as page title.
* **module** - the module this page belongs to.
* **layout_id** - page layout to use, this is id of the record from `sys_pages_layouts` table.
* **visibile_for_levels** - bit field with set of member level ids. To use member level id in bit field - the level id minus 1 as power of 2 is used, for example:

    * user level id = 1 -> 2^(1-1) = 1
    * user level id = 2 -> 2^(2-1) = 2
    * user level id = 3 -> 2^(3-1) = 4
    * user level id = 4 -> 2^(4-1) = 8
* **visibile_for_levels_editable** - it determines if `visibile_for_levels` field is editable from page builder, visibility options can be overriden by custom class and shouldn't be editable in this case.
* **url** - the page url, if it is static page.
* **meta_description** - meta description of the page.
* **meta_keywords** - meta keywords of the page.
* **meta_robots** - instructions for search bots.
* **cache_lifetime** - number of seconds to store cache for.
* **cache_editable** - it determines if cache can be edited from page builder.
* **deletable** - it determines if page can be deleted from page builder.
* **override_class_name** - user defined class name which is derived from `BxTemplPage`.
* **override_class_file** - the location of the user defined class, leave it empty if class is located in system folders.

Page can select appropriate menu automatically if `module` and `object` fields in `sys_objects_page` table are matched with `module` and `name` fields in `sys_menu_items` table.

**2.** Add page blocks to `sys_pages_blocks` table:

* **object** - page object name this block belongs to.
* **cell_id** - cell number in page layout to place block to.
* **module** - module name this block belongs to.
* **title** - block title.
* **designbox_id** - design box to use to diplay page block, it is id of the record from `sys_pages_design_boxes` table.
* **visibile_for_levels** - bit field with set of member level ids. To use member level id in bit field - the level id minus 1 as power of 2 is used, for example:

    * user level id = 1 -> 2^(1-1) = 1
    * user level id = 2 -> 2^(2-1) = 2
    * user level id = 3 -> 2^(3-1) = 4
    * user level id = 4 -> 2^(4-1) = 8

* **type** - block type:
    * **raw** - HTML block, displayed in page builder as HTML textarea.
    * **html** - HTML block, displayed in page builder as visual editor, like TinyMCE.
    * **lang** - translatable language string, displayed in page builder as editable language key.
    * **image** - just an image, displayed in page builder as HTML upload form.
    * **rss** - RSS block, displayed in page builder as editable URL to RSS resource, along with number of displayed items.
    * **menu** - menu block, displayed as menu selector.
    * **service** - to display block content, the provided service method is used.
* **content** - depending on `type` field: