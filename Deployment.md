## To modify this extesion
1. Pull your copy of this GitHub repository, or clone if you have not done it before. For example, we Suppose that you have your copy in ~/Dev/UML-Elements.
2. Modify the version info, contained in description.xml file of ~/Dev/UML-Elements/Extension.
3. Generate the extension using ./create_extension.sh from ~/Dev/UML-Elements.
4. Install the generated OCT file using Tools/Extension manager menu of any Libreoffice application.
5. Modify the gallery from any Libreoffice application.
6. Copy files from "~/.config/libreoffice/4/user/uno_packages/cache/uno_packages/rand_tmp_directory" in UML-Elements/Extension/gallery and commit you changes to you local git (with "add -u" and "commit"
7. Repeat from step 5 until you complete the new release. 

## To publish a new release
After several commits perhaps you want to create and publish a new extension release. To do that:

- Generate the extension using ./create_extension.sh
- Test the generated OXT file to libreoffice/extensions web
- Upload the generated OXT file to libreoffice/extensions web
- Modify the update.xml file of ~/Dev/UML-Elements to point to the new OXT file that is in libreoffice/extensions.
- Commit and push the changes to GitHub.
- Once more, generate the extension using ./create_extension.sh
- Remove the extension from Libreoffice using Tools/Extension manager menu of any Libreoffice application.
- Install the previous version of the extension.
- Test to update to the new version from Tools/Extension manager menu of any Libreoffice application.


