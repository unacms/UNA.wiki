This module allows you to transfer content easy from **Dolphin 7.2.x and upper** versions to UNA site.

### Installation & Configuration
You need to be sure that your **Dolphin script and UNA site** are located on one server, because only in this case it is possible to perform migration. Also if you have modifications on the site which removed or renamed fields in original Dolphin's database tables, you may have problems during transferring modified modules.

#### Installation:
1. Download **Dolphin migration tool** App in **UNA Apps Market** and install it.

![App Market](http://aqbsoft.com/img/2018-04-12_12-29-43.png)

2. Defined on the **Settings page** path to the **root of the Dolphin script**. The simplest way to find path is to open **inc/header.php** file and copy **``` $dir['root'] ```** value, then put it to **Define path to the root Dolphin's folder** text box and save.

![Set Path](http://aqbsoft.com/img/2018-04-12_12-47-50.png)

When you save the option, script will check tables in Dolphin and select data items which contain records, they will be added to the migration list.

#### Available content for transfer:

**Dolphin Data           -> UNA Apps**
* Profiles             -> **Persons App**
* Profile Fields     -> **Persons Fields**
* Blogs         -> **Posts App**
* Groups         -> **Groups App**
* Events         -> **Events App**
* Photos         -> **Albums App**
* Videos         -> **Albums App**
* Messages         -> **Conversation App**
* Forum         -> **Discussions App**
* Polls         -> **Polls App**
* Files         -> **Files App**
* Store          -> **Market App**
* Shoutbox         -> **Jot Messenger**
* Simple Messenger     -> **Jot Messenger**
* Ray Chat          -> **Jot Messenger**
* Timeline          -> **Timeline**


3. Go to **Data Transfer** page, where you may see all available modules which can be transferred.

![Transfer table](http://aqbsoft.com/img/2018-04-12_14-09-14.png)

### Table columns:
* **Data** - it is name of the data for transferring.

* **Records number** - maximum records number which can be transferred to **UNA site**.

**Note:** Real transferred number may differ from this value, because there are a few conditions and filters through which each record should be passed prior to transfer.

**For example:** If you try to transfer a member with existed **Nickname**, this Profile will not be skipped.
 
* **Status** - It shows the migration status.
Possible variants: _Not started Yet_, _Already started_, _Finished_, _Error occurred_. First two variants allow to run migration again.
* **Actions** - When you run migration for selected Data, one _**special field**_ is created in main table into which transfer is performed. It allows to track already migrated records.

There are two buttons in **Actions column** exist:

1) **Remove additional fields for transfer** - If you click on it, _**special field**_ will be removed from the main table and you will have original table's structure.

2) **Remove transferred content** - This option allows to remove all records which were transferred for selected Data. It may be useful in case when you would like to test how transferred content may look or because of some problems during the transfer and etc...

### How to run migration:
You may select bulk of Data items for transfer using right check box and then press **Star Transfer** button at the very left bottom of the page. When the trasnfer is finished you will see popup alert about it. Also each button has confirmation message before execution, don't hesitate to click on them.

**Note:** When any of Data items are transferring, there are not only main table's records are migrating, but also additional information connected the with them.

**For example:** With media files, albums, groups and etc, also **comments** are transferring. With Profiles records their **friends** and **avatars** are migrated. Groups, Events **participants** and pictures also will be transferred. Thus it may take more time then you expected.

### Recommendation:
If you have many records (for instance **more then 3000 Profiles** or more then **1000 events** with many images), it would be better to perform each transfer separately. It means to select only one item from Transfer list and press **Start Transfer**.
Since data transfer is performed in real time and each server has its own time limits for script execution, there are may be some problem if the script stops to work during transfer. If you don't get any **bug reports** from **UNA site** or you think transfer takes much more time then it should take, you may try to run transfer again. If the same problem appear, you may check the browser console in order to find the errors or contact us via support tickets.
