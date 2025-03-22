## To modify this extension follow these steps:
1. Pull your copy of this GitHub repository, or clone if you have not done it before. For example, we Suppose that you have your copy in "\~/[YouDevDirectory]/UML-Elements".
2. Modify the version info, contained in description.xml file of "\~/[YouDevDirectory]/UML-Elements/Extension".
3. Generate the extension using ./create_extension.sh from "\~/[YouDevDirectory]/UML-Elements".
4. Install the generated OXT file using Tools/Extension manager menu of any Libreoffice application.
5. Modify the gallery from any Libreoffice application.
6. Copy files from "\~/.config/libreoffice/4/user/uno_packages/cache/uno_packages/[rand_tmp_directory]/UML_Elements-[version]/gallery" to "\~/[YouDevDirectory]/UML-Elements/Extension/gallery" and commit you changes to you local git (with "add -u" and "commit").
7. Repeat from step 5 until you complete the new release. 

## To publish a new release:
After several commits perhaps you want to create and publish a new extension release. To do that:

1. Generate the extension using ./create_extension.sh
2. Remove the extension from Libreoffice using Tools/Extension manager menu of any Libreoffice application and install the new generated one.
3. Test the generated OXT file.
3. Repeat from step 1 until you are sure that all works correctly.
4. Once you are sure that the new extension works, upload the generated OXT file to libreoffice/extensions web
5. Modify the "update.xml" file of "\~/[YouDevDirectory]/UML-Elements" to point to the new OXT file that is in libreoffice/extensions.
6. Commit and push the changes to GitHub. Then you have to wait a pair of hours, until the link to the raw update.xml file were updated. This link is used from "description.xml" and has been created using raw.githubusercontent.com.
7. Remove the extension from Libreoffice using Tools/Extension manager menu of any Libreoffice application.
8. Install the previous version of the extension form libreoffice/extensions.
9. Test to update to the new version from Tools/Extension manager menu of any Libreoffice application.
10 . If all works you are finish. In other case go to step 5.
