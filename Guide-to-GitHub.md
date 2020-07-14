## The essentials

Clone a repo <br>
`git clone https://github.com/UTCogNeuroLab/AgingStudy` <br>

Pull the latest version of a repo <br>
`cd /path/to/local/repo` <br>
`git pull` <br>

Make changes! <br>

Add your file changes to the list of tracked files <br>
`git add file_i_changed.txt` <br>

Commit your changes with a brief message <br>
`git commit -m 'this is what i changed!'` <br>

Check the status of your tracked files <br>
`git status` <br>

If all looks good, push your changes to GitHub <br>
`git push` <br>

Remove a file from the tracked files <br>
`git rm file_i_changed.txt` <br>

To permanently ignore a file so that git does not track it and changes are not pushed to GitHub, edit the .gitignore file in the main directory <br>
`nano .gitignore` <br>

To fetch the most recent changes to an upstream branch: <br>
`git pull upstream master`
