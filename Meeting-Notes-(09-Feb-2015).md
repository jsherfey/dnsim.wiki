DNSim dev (todo)
merge salva's codegen branch with dev (inspect/compare each function)
create new feature branch off updated dev for the following changes:
git checkout -b dev_cleanup
remove dead code
obsolete functions: biosim(), buildmodel2()
CharacterizeCells() (and call in biosimdriver())
consider: biosim_plots(), biosimulator()?, extractfeatures(), getCharParms(), getcharacteristics(), getfeatures(), loadspec()?, plotcharacteristics(), prepare_spec()?, (simdriver or biosimdriver), studydriver()?
remove all commented code from all functions
combine (then remove) runsim() and simstudy() => call runsimulations()
rename fields and restructure sim_data
model structure: (model.nodes,connections,implementation,sim_data)
spec => "model"
spec.model => model.implementation 
sim_data => model.sim_data
sim_data structure:
put raw simulation data in model.sim_data
sim_data.labels = {'TC_iNa_m', ...}
sim_data.TC_iNa_m.raw [time x cells]
sim_data.params (dt, tstart, tstop, solver)
sim_data.git_hash
consider: sorting vars in raw data (global state var => vars by mech)
improve builmodel() override syntax
modify mechanism search path (eg, get_mechfiles()) new standards below
documentation needed
user
model specification (mechanism files, model structure)
user workflow (buildmodel(), runsimulations(), plots and analysis)
developer
model structure
sim_data structure

Mechanism standards
mechanism groups
toolbox (/dnsim/examples - with tutorials on github wiki; /dnsim/database)
infinitebrain.org
personal projects
files/names
directory hierarchy
directories: Field => (intrinsic, connection) => Context => [files]
Field = "neuroscience", ...
naming conventions
file names: MechName_###_Descriptor (eg, naf_001_tc)
Need aliases to standardize names
currents: h = (h,AR), ks = (M,ks)
cells: RE = (RE,nRT,TRN)
eg, /dnsim/database/neuroscience/intrinsic/HH/naf_001_tc
comments to provide
references to papers
variable names used in paper
units

Developer Workflow
for significant features:
create issue
create feature branch on origin
make changes
commit to feature
push changes to origin
make pull request to merge with dev
for small cosmetic changes:
create local feature branch
make changes
commit changes to local feature branch
merge changes with local dev branch
push dev to origin

Topics for next meeting (Friday 2p)
0. update on implementation of things today
1. obtaining currents, etc
2. data analysis
3. output data formats
4. discrete-event simulation
5. codegen
6. discuss: unit testing (per function)
- other issues (eg, instruction monitor)



Background:
doc
http://git-scm.com/doc
http://git-scm.com/book/en/v2/GitHub-Contributing-to-a-Project
http://stackoverflow.com/questions/11582995/what-is-the-fork-pull-model-in-github
austin description
master: stable version deployed
=> "develop" branch (where all the action happens): 
=> "feature1" branch
merge feature1 into deveop
terms
fetch = download code
merge = get changes across branches or merge within branch
pull = get changes within branch ( = fetch + commit; tries auto-merge)
"origin" = name of machine that holds the master branch
process
copy repo: git clone git@github.com:jsherfey/dnsim.git
lists branches: git branch => (asterisk marks current branch)
create new branch: git checkout -b dev
switch branches: git checkout master (switch to master branch)
push new branch: git push -u origin dev
[make changes to dev]
commit changes to dev: git commit
push changes to dev: git push
send pull request to merge with master (do this on github)
