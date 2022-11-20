## To modify this extesion
- Clone this GitHub repository in a directory. For example in ~/Dev/UML-Elements
- From this directory create the extension using ./create_extension.sh
- Install the generated OCT file using Tools/Extension manager menu of any Libreoffice application.
- Modify the gallery from any Libreoffice application.
- Copy files from "~/.config/libreoffice/4/user/uno_packages/cache/uno_packages/rand_tmp_directory" in UML-Elements/Extension/gallery
- add -u
- commit -m "Commit message"

## To publish a new version
After several commits perhaps you want to create and publish a new extension version. To do that:

- Modify version in description.xml file of ~/Dev/UML-Elements/Extension.
- Generate the extension using ./create_extension.sh
- Test the generated OXT file to libreoffice/extensions web
- Upload the generated OXT file to libreoffice/extensions web
- Modify the update.xml file of ~/Dev/UML-Elements to point to the new OXT file in libreoffice/extensions.
- Once more, generate the extension using ./create_extension.sh
- Remove the extension from Libreoffice using Tools/Extension manager menu of any Libreoffice application.
- Install the previous version of the extension.
- Test to update to the new version. 
- Commit and push the changes to GitHub.


