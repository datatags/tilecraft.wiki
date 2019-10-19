Compiling is made super easy with the [Scratch with Git](https://github.com/datatags/scratch-with-git) scripts.  There are a couple things you'll need before you begin, though.
* A Windows PC (as all the scripts are .bat files, a Windows PC is required)
* 7-Zip (optional, but highly recommended)
* Git Bash (or use the green download button on both repositories)
* Perl interpreter (optional. required if you want to submit a pull request to this repository)

Complete procedure:
1. Clone (or download) repositories of both TileCraft and Scratch with Git (git clone \<repo URL\>)
2. Copy compile.bat and decompile.bat from scratch-with-git into the cloned TileCraft folder.
3. Run compile.bat by double-clicking from Windows Explorer. Follow the on-screen prompts.
4. There should now be a project called tilecraft.sb3 in the TileCraft folder. You can open it in Scratch Desktop or upload it to the online editor.
If you want to help us and submit some code to the repository, save the project back to the TileCraft folder (overwrite the old one), delete the folder in tilecraft called tilecraft, and double-click on decompile.bat. Then just fork it, add, commit, and push changes to your fork, and create a pull request.