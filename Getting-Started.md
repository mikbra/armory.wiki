#Introduction
Armory is a deployment tool to distribute binary packages of configurations and binaries to your servers.

##Fundamental concepts

### Repository
Is a remote or local directory containing multiple components with configurations aligned to a specific branch.

### Branch
A set of configurations (environment or setup) under which a component can run. Ex. dev versus prod, dev and prod being seperate branches.

#HowTo

**Checkout**

    armory checkout ssh://armory@myserver/remote/dir/dev.armory

Will checkout the dev branch from myserver to the current directory.

**Update/Pull**

    armory pull [-u|--update]

Pull changes to branch (-u|--update will update the branch configuration) and pull any changes to packages.