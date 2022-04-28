# myGallery

A high school capstone project, by Victor Yao. For practice and experience!

Use this gallery application as a hub to manage your photos, gifs, videos, and audio locally. Provides easy tagging and filtered search functionality.

**Important: It is impossible to delete the file or compromise the original media through the program.**

**Disclaimer: The program is _not_ signed with a code signing certificate. This may result in false positive antivirus alerts/actions. Sorry!**

<br />

## How to use

Introduction to usage of the application.

### Adding files 

To get started, drag and drop your media into the center area, or press the `+` button.

><img src="https://user-images.githubusercontent.com/55715390/165031225-e61d733f-9d66-4bcb-aceb-c0e3c1b821de.png" width="750" />

Adding files can also be achieved through `File -> Add Items...` or by right clicking the center area.

><img src="https://user-images.githubusercontent.com/55715390/165159644-2e698378-901d-4e50-9499-43eef36887e8.png" width="250" />
><img src="https://user-images.githubusercontent.com/55715390/165159703-598c4fc9-0a16-40e4-a765-10739d4d686c.png" width="250" />

Adding items into the program enters them into an embedded database. You should now be able to view previews of your files in the center area. These thumbnails are stored in a folder on your computer. View this folder through `View -> Thumbnails`.

><img src="https://user-images.githubusercontent.com/55715390/165164045-a1479aed-e986-4bc7-a33e-24090b598656.png" width="250" />

### Removing files

Select the items you wish to remove, and press the `-` button. <br />
Right clicking also allows you to remove items, along with revealing additional options.

><img src="https://user-images.githubusercontent.com/55715390/165198064-05d7cb62-6a21-4870-9464-935557964156.png" width="250" />

### Search

To search your media, type keywords into the search bar, and press the search button or press `enter` on your keyboard. <br />

><img src="https://user-images.githubusercontent.com/55715390/165199000-f7719807-3437-458b-8246-c73799ec32c8.png" width="750" />

The dropdown beside the search button allows you to select which attributes to search by.

><img src="https://user-images.githubusercontent.com/55715390/165199471-60855e43-5d66-4472-9de5-a3f9a50005a8.png" width="500" />

You can search by filename, filetype, tags, or any combination of the three. <br />

Sort your files by date added, filename, filetype, and date created, and choose ascending or descending order.

><img src="https://user-images.githubusercontent.com/55715390/165200291-b3966450-7272-4c4f-ad0b-fa7023dcacca.png" width="500" />
><img src="https://user-images.githubusercontent.com/55715390/165200375-d81101c6-b25b-4d99-a17b-52a45e77ec29.png" width="500" />

<br />

Further organize your items with tags!

### Tags

To see your tags, go to `View -> Tag Manager`. You can create a tag similarly to adding a file; use the `+` button or right click.

><img src="https://user-images.githubusercontent.com/55715390/165200871-eff3d24a-c076-4c3f-9965-4d9b2271fbc2.png" width="250" />

You may create multiple tags at once, by separating each name with spaces.

><img src="https://user-images.githubusercontent.com/55715390/165201227-bad5e660-637c-4ef8-b0bb-e907c6b298ba.png" width="250" />

Searching and sorting is also available for tags.

><img src="https://user-images.githubusercontent.com/55715390/165201572-81038894-bb06-46eb-af93-d890b435582d.png" width="250" />

Remove tags with the `-` button or by right clicking.

><img src="https://user-images.githubusercontent.com/55715390/165682887-cf72567b-3d8f-4c9a-a8bf-77f486cea2db.png" width="250" />

Rename tags by double clicking on them or by right clicking.

><img src="https://user-images.githubusercontent.com/55715390/165682956-f813815f-bdfe-4c2e-a6a7-4824ade86a11.png" width="250" />
><img src="https://user-images.githubusercontent.com/55715390/165683015-f8c979f7-560b-4767-bcba-4d8d20f45c3f.png" width="250" />

### Preferences

In the preferences window, you can customize the program's appearance. Select a font, font size, and a theme. <br />
Press `apply` to apply your changes, or press `cancel` to exit.

><img src="https://user-images.githubusercontent.com/55715390/165202340-d896f773-a761-44ee-93b6-0b27d122285c.png" width="250" />

Two themes currently exist: Light and Dark. Light is selected by default.

><img src="https://user-images.githubusercontent.com/55715390/165202615-ec70da18-4962-4dda-af2d-74f124d3c3b8.png" width="250" />
><img src="https://user-images.githubusercontent.com/55715390/165202755-03ebfef6-04fa-4513-82d8-6919d522aaa6.png" width="250" />
><br />
><img src="https://user-images.githubusercontent.com/55715390/165203030-cf1719d1-1e6d-45f0-8a74-6246f0130f10.png" width="500" />
><img src="https://user-images.githubusercontent.com/55715390/165202817-788132ed-80b0-4f22-855f-5c819f2c7147.png" width="500" />

## About

This application was created with Java 8 and JavaFX 14, with SQLite 3 used for the database.

### Credits

All icons are sourced from [Icons8](https://icons8.com/).

Gif encoding/decoding done with [gifsockets](https://github.com/videlalvaro/gifsockets). <br />
Thumbnails created with [Thumbnailator](https://github.com/coobird/thumbnailator) and [JCodec](https://github.com/jcodec/jcodec).