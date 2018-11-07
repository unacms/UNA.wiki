This module allows easily to transfer content from **Dolphin 7.2.x and upper** versions to an UNA site.

### Installation & Configuration
In order to perform the migration, you need to be sure that your **Dolphin script and UNA site** are located on the same server. It is necessary to copy and past media files and to work dith database.

**Note:** If you have some changes in original Dolphin's database tables (espacially renamed or removed original fileds), it may influence on result transferred data.

### Installation:
#### 1. Download **Dolphin migration tool** App in **UNA Apps Market** and install it.
![App Market](http://aqbsoft.com/img/2018-04-12_12-29-43.png)
#### 2. On settings page you may found 2 options:
* If account with the same NickName or Email already exists, then to overwrite its info.
This option is useful if you already have account on current version with the same Nickname as in Dolphin. If you enable this option all existed on UNA accounts will be updated using profiles' info from Dolphin and don't forget that info of your current logged member may be also updated and you can be logged out.
![Set Path](http://aqbsoft.com/img/2018-11-07_22-35-32.png)

* **Use NickName instead of Profile's FullName** - this option allows to set user's NickName instead of FullName.
* **Transfer photo albums even if they are empty** - this options is usfull in case if you like trasnfer photo albums in cease if they are don't content any media files. There are only albums names, creation dates and uri.

When you you define the options specifically to your needs. You need to go to **Data Transfer** page, where you may see textbox - **Define path to the root Dolphin's folder** and two buttons (Save and Clean). Here you should 
set path to the **root of the Dolphin script** and simplest way to find the path is to open **inc/header.php** file of your Dolphin script (which is located on the same server as UNA) and copy **``` $dir['root'] ```** value, then put it to **Define path to the root Dolphin's folder** text box and save. When you save the option, the script will perform tables check-up in Dolphin and select data with records.

#### Content available for transfer:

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
* Quotes          -> **Quote of the day**
* Membership Levels -> **Paid Levels**, **Permissions**

![Transfer table](http://aqbsoft.com/img/2018-04-12_14-09-14.png)

### Table columns:
* **Data** - is name of the data for transfer.

* **Records number** - is maximum records number which can be transferred to **UNA site**.

**Note:** Real transferred number may differ from **Records number**, because there are a few conditions and filters through which each record should be passed prior to transfer.

**For example:** If you try to transfer a member with existed **Nickname**, this Profile will not be skipped.
 
* **Status** - shows the migration status.
Possible variants: _Not started Yet_, _Already started_, _Finished_, _Error occurred_. The first two variants allow you to run migration again.
* **Actions** - When you start migration for selected Data, additional _**special field**_ will be created in the main table for transferring. This field allows control of already migrated records.

There are two buttons in **Actions column** exist:

1) **Remove additional fields for transfer** - If you click on it, _**special field**_ will be removed from the main table and you will have original table's structure.

2) **Remove transferred content** - This option allows to remove all records which were transferred for selected Data. It may be useful in case if you want to test how transferred content may look or remove content appeared due to incorrect transferring and etc...

### How to run migration:
You may select bulk of Data items for transfer using right checkbox and then press **Star Transfer** button at the very left bottom of the page. When the transfer is finished you will see popup alert with appropriate status. Also each button has confirmation message appeared before execution.

**Note:** In process of Data transferring in spite of main table's records will be transferred additional information as well.

**For example:** With media files, albums, groups and etc, also **comments** will be transferred, with Profiles records their **friends** and **avatars** will be transferred, with Groups, Events **participants** and pictures also will be transferred. Thus, it may take more time then you expected.

### Recommendation:
If you have many records (for instance **more then 3000 Profiles** or more then **1000 events** with a lot of images), it would be better to perform each transfer separately. It means to select only one item from Transfer list and press **Start Transfer**.
Since data transfer performs in real time and each server has its own time limits for script execution, it may stop working during the transferring process. If you don't get any **bug reports** from **UNA site** or you think transfer takes much more time then it should take, you may try to run transfer again. If the same problem appears, you may check the browser console in order to find the errors or contact us via support tickets.
