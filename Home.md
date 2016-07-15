# Introduction
This repo serves as a toy example of how to use the build process on Travis-CI to push updates back to Github. The basic idea is as follows: (1) We have some code that does some processing for us, (2) we want that processing to take place as part of the Travis build process after each Github commit, and (3) we want the result pushed back to the README on Github. 

In our particular case, we have a simple Python program that generates the [hailstone sequence](https://en.wikipedia.org/wiki/Collatz_conjecture) of a given integer. Our program takes as input a plain text file (`input.txt`). That plain text file holds a single positive integer. Our program takes that integer and computes its hailstone sequence. The resulting hailstone sequence is then appended to the README file on our `gh-pages` branch of this repo.

# Requirements
To run this from your own machine, the following are necessary:
- Git installed on your local machine
- A Github account
- A Travis-CI account 

# Build Process
Assuming you have the requirements listed above and you've set up the accounts, here are the steps to run this from your own machine.

1. Clone this repo to your local machine using `git clone https://github.com/paulstey/travis_pushback`.

2. Go to Github and create a repository; let's call it `travis_test`. This will be where you push to from your local machine.

3. Now go to your Github settings page and generate a personal access token that has repo privileges. The token is an alphanumeric string of about 40 characters. Copy this to your clipboard or a text file.

4. Once you've created the `travis_test` repo and have the token, go to your Travis-CI account, and add this repo to the list of repositories that Travis tracks for you. This is done by clicking the `+` sign next to _My_ _Repositories_ on the landing page.

5. Now you need to add the Github token as an environment variable for this repo in Travis. This is done by selecting the repo in Travis, and then _More_ _Options_ >> _Settings_ >> _Environment_ _Variables_. Enter the name of the environment variable as `GH_TOKEN`, and then paste the alphanumeric from Step 3 in the _Value_ text entry box.

6. On your local machine, go to the directory where you cloned the `travis_pushback` repo in Step 1. We need to change the remote repo you'll be pushing to from here. This is done by running `git remote set-url origin https://github.com/USERNAME/travis_test.git`, where `USERNAME` is your Github account's username.

7. Before making the first commit, make sure that the last line in `.travis.yml` calls the `initial_push.sh` shell script. For all subsequent commits, you'll want to change this to `all_other_pushes.sh`.

8. You must also edit the environment variables in `env` section of the `.travis.yml` file. They must reflect your Github username, email, and the name of your Github repo (in this example `travis_test`).

9. Save the integer for which you want the hailstone sequence in the file `input.txt`.

10. Run `git add -A` from inside the directory you cloned in Step 1.

11. Run `git commit -m "initial commit"`

12. Run `git push origin master`. 

13. Assuming everything has gone as planned, this initial commit will push the local repo to your Github, and it will trigger a build on Travis-CI. This build might take a few minutes. When it is complete, it will have created a new branch on your Github repo called `gh-pages`. The README file on this new branch will have the result of the hailstone sequence for the integer you entered in Step 8.

14. After the first commit you should edit the `.travis.yml` file so that the last line is calling the `all_other_pushes.sh` shell script. You can then generate additional hailstone sequences and have them appended to the README by repeating Steps 8 through 11.
