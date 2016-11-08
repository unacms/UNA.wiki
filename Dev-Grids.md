Grid allows to display some data as grid with ready to use features:

* paginate
* reordering
* sorting
* search
* actions

The advantages of the new system:

**Less code to write** - so you can concentrate on the main functionality.  
**Flexibility** - you can turn on/off ready features or override it for the custom behavior.

Grid is working together with [[Pagination|Dev-Pagination]] to look through the data in the grid.

## Creating the new Grid object

**1.** Create Grid object, add record to `sys_objects_grid` table:

* **object** - name of the grid object, in the format: vendor prefix, underscore, module prefix, underscore, internal identifier or nothing; for example: `bx_profiles_admin` - to display profiles in admin panel.  
* **source_type** - type of the source data:  
    * **Sql** - the source is SQL query.
    * **Array** - the source is serialized array.
* **source** - the source data, different for each `source_type`:  
    * **Sql** - the SQL query string, without `ORDER BY` and `LIMIT` clauses, these clauses are added automatically for sorting, pagination and filtering.
    * **Array** - 2 dimentional serialized array string.
* **table** - table name (if `source_type` is `Sql`), to automatically update order field and delete records.
* **field_id** - name of the ID field.
* **field_order** - name of the order field.
* **field_active** - name of the field which determines if the row is active or disabled. This field is used to display row as disabled (ususally as grayed out). The following functions can be overrided for custom behavior:  
    * `_switcherChecked2State` and `_switcherState2Checked` - override these functions if value of `field_active` field is different from `0` and `1`.
    * `_enable` - for custom behavior upon activation/deactivation.
    * `_isRowDisabled` and `_isCheckboxDisabled` - for displaying disabled rows which is not related to `field_active` field.
    * `_isSwitcherOn` - to display rows which are active/disabled by default.  
* **paginate_url** - URL of the page for the grid, set it empty for AJAX paginate, or specify the url for regular page reloading in paginate, with the following markers:
    * **{start}** - starting record to show data from.
    * **{per_page}** - number of records per one page.
* **paginate_per_page** - number of records per one page.
* **paginate_simple** - show full or simple paginate, the following values are supported:  
    * **NULL** - show full(big) paginate.
    * **''**(empty string) - show simple(small) paginate.
    * **'some url'** - show simple(small) paginate with "View All" link to the specified URL.
* **paginate_get_start** - GET variable name for `start`.
* **paginate_get_per_page** - GET variable name for `per_page`.
* **filter_fields** - comma separated list of field names to search in; if field contains language key then it is better to specify it in `filter_fields_translatable`.
* **filter_fields_translatable** - comma separated list of field names to search in its translations; enter field name here if field contains language key.
* **filter_mode** - search mode:
    * **like** - use `SQL LIKE` expression for search, if `source_type` is not `Sql` it doesn't matter.
    * **fulltext** - use `MATCH ... AGAINST` expression for search, if `source_type` is not `Sql` it doesn't matter.
    * **auto** - use `like` or `fulltext`, depending on `useLikeOperator` setting option.
* **sorting_fields** - comma separated field names, which will be allowed for sorting, if field contains language keys, specify it in `sorting_fields_translatable` field instead.
* **sorting_fields_translatable** - comma separated field names which need to be sorted by translations, enter field name here if field contains language key.
* **visibile_for_levels** - bit field with set of member level ids. To use member level id in bit field - the level id minus 1 as power of 2 is used, for example:
    * user level id = 1 -> 2^(1-1) = 1
    * user level id = 2 -> 2^(2-1) = 2
    * user level id = 3 -> 2^(3-1) = 4
    * user level id = 4 -> 2^(4-1) = 8
* **override_class_name** - user defined class name which is derived from `BxTemplGrid`.
* **override_class_file** - the location of the user defined class, leave it empty if class is located in system folders.

**2.** Specify field names (columns in the grid) in `sys_grid_fields` table:

* **object** - name of the Grid object.
* **name** - name of the field, it must refer to the SQL field name in the case of `Sql source_type` or index of the 2 dimentional array in the case of `Array source_type`.
* **title** - title of the field, the language key.
* **width** - width of the column in % or px, pt, etc.
* **translatable** - if field contains language key and it is needed to display translation for this key - set it to **1**, by default - **0**.
* **params** - searialized array of additional params:
    * **display** - display function from `BxDolFormCheckerHelper` class, for example to convert unix timestamp to the regular date/time string.
    * **attr_cell** - tag attributes for the data cell.
    * **attr_head** - tag attributes for the header cell.
* **order** - order of the field.

There are some fields which are always available, additionally to the provided set of fields:

* **order** - display column as dragable handle, it makes sense if you have data ordered by some field and it is specified in `field_order`, `field_id` and `table` fields; reordering is not correctly working with paginate, so make sure that `paginate_per_page` number is big enough to show all records; reordering is working with `Sql source_type`.
* **checkbox** - display column with checkboxes, so several records can be selected for bulk action; you need to specify `field_id` field, so every checkbox have unique row id; you need to specify **bulk** actions separately in `sys_grid_actions` table; you can override `_isCheckboxSelected` function to display checkbox as checked by default.
* **actions** - display column with single actions, displayed as buttons; you need to specify `field_id` field, so every action is provided with unique row id; you need to specify **single** actions separately in `sys_grid_actions` table.

**3.** Add actions to `sys_grid_actions` table:

