This page summarise the approach to git repos, branches, tags to manage different learning exercises & portfolio stuff.

# Overarching model

Repo --> system of related builds
Branches --> experiments within a family of builds/approaches/learning objectives
Tag --> milestones & human-readable history

# Within a repo

Overall, using the basic `main --> dev --> feature` workflow. 
* main is always deployable, bug-free, with clear instructions to run.
* dev is ongoing work in some direction I want to explore
* feature can be sidetracks, debugging something, active testing.

Once a line of inquiry is "done":
1. test & ensure working
2. merge back into main
3. test & ensure working
4. tag for history: "v0.3 flask", "v0.4 flask + ALB", etc.