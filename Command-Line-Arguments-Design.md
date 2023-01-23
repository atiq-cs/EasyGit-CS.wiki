New CLA Design,
Push modified files,

    GitUtil push

Push all files,

    GitUtil push --all

Push single file,

    GitUtil push --singlefile file_path

TODO: update this doc based on c4871660f

## No force push
Essentially this create a new commit and pushes it without any problem.

Push only modified files

    GitUtil push mod
    # Or
    GitUtil push modified

will ask for a commit message if a commit file path is not specified in settings (json file).

## Force push
Since we are modifying a previous commit a force push is required.

Edit last commit message and force push.

    GitUtil push message

To also update files of last commit along with the message

    GitUtil push mod --amend

A force push is prevented if somebody pushed change into the repository after last push.

## Branch Commands
We only have following branch operation,

    $ GitUtil branch init

This completes following operations in batch,
* Renames current branch to default branch.
* Pushes the new branch to upstream.
* Deletes the old branch from upstream.

## Check Information on Current Committer

To view current author and repository info,

    $ GitUtil info
    Local Repo: D:\Code\FunApp
    Author: Cool Geek
    Email: too_cool@coder.com
    Branch: refs/heads/dev
    SHA: 456be7676