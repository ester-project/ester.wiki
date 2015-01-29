# Workflow 
The `master` branch stores official ESTER's releases. Every release is tagged in the `master` branch.

The `dev` branch is the branch to use to push commits between releases.

# Modifying the Code
If you want to contribute, please feel free to clone the repository and either send patches by email to ester-dev@irap.omp.eu or clone the repository in github and submit pull requests.
> Remember that you should fork off of the `dev` branch to ease merging you feature into the next ESTER's release.

# Releasing
As said earlier, new releases should go to the master branch. When the `dev` branch is mature enough to be released:

1. Freeze the current version by creating a branch called `release-x.y` where `x.y` is the release series (e.g., 1.1).
1. Checkout this branch and edit VERSION to set `greek` to rc1.