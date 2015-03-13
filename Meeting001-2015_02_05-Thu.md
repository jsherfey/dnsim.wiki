- attending: Salva Ardid, Jason Sherfey, Austin Soplata
- DNSim dev (todo)
    - merge salva's codegen branch with dev (inspect/compare each function)
    - create new feature branch off updated dev for the following changes:
        `git checkout -b dev_cleanup`
    - remove dead code
        - obsolete functions:
            - biosim()
            - buildmodel2()
            - CharacterizeCells() (and call in biosimdriver())
            - consider:
                - biosim_plots()
                - biosimulator()?
                - extractfeatures()
                - getCharParms()
                - getcharacteristics()
                - getfeatures()
                - loadspec()?
                - plotcharacteristics()
                - prepare_spec()?
                - (simdriver or biosimdriver)
                - studydriver()?
        - remove all commented code from all functions
    - combine (then remove) runsim() and simstudy() => call runsimulations()
    - rename fields and restructure sim_data
        - model structure: (model.nodes,connections,implementation,sim_data)
            - spec => "model"
            - spec.model => model.implementation
            - sim_data => model.sim_data
        - sim_data structure:
            - put raw simulation data in model.sim_data

                ```{matlab}
                sim_data.labels = {'TC_iNa_m', ...}
                sim_data.TC_iNa_m.raw [time x cells]
                sim_data.params (dt, tstart, tstop, solver)
                sim_data.git_hash
                ```

            - consider: sorting vars in raw data (global state var => vars by mech)
    - improve buildmodel() override syntax
    - modify mechanism search path (eg, get_mechfiles()) new standards below
    - documentation needed
        - user
            - model specification (mechanism files, model structure)
            - user workflow (buildmodel(), runsimulations(), plots and analysis)
        - developer
            - model structure
            - sim_data structure

- Mechanism standards
    - mechanism groups
        - toolbox (/dnsim/examples - with tutorials on github wiki; /dnsim/database)
        - infinitebrain.org
        - personal projects
    - files/names
        - directory hierarchy
            - directories: Field => (intrinsic, connection) => Context => [files]
            - Field = "neuroscience", ...
        - naming conventions
            - file names: `<MechName>_<###>_<Descriptor>` (eg, naf_001_tc)
            - Need aliases to standardize names
                - currents: `h = (h,AR), ks = (M,ks)`
                - cells: `RE = (RE,nRT,TRN)`
            - eg, `/dnsim/database/neuroscience/intrinsic/HH/naf_001_tc`
    - comments to provide
        - references to papers
        - variable names used in paper
        - units

- Developer Workflow
    - for significant features:
        1. create issue
        2. create feature branch on origin
        3. make changes
        4. commit to feature
        5. push changes to origin
        6. make pull request to merge with dev
    - for small cosmetic changes:
        1. create local feature branch
        2. make changes
        3. commit changes to local feature branch
        4. merge changes with local dev branch
        5. push dev to origin

- other issues (eg, instruction monitor)
    - Background:
        - doc
            - http://git-scm.com/doc
            - http://git-scm.com/book/en/v2/GitHub-Contributing-to-a-Project
            - http://stackoverflow.com/questions/11582995/what-is-the-fork-pull-model-in-github
        - austin description
            1. master: stable version deployed
            2. => "develop" branch (where all the action happens):
                3. => "feature1" branch
                4. merge feature1 into deveop
        - terms
            - fetch = download code
            - merge = get changes across branches or merge within branch
            - pull = get changes within branch ( = fetch + commit; tries auto-merge)
            - "origin" = name of machine that holds the master branch
    - process
        1. copy repo: `git clone git@github.com:jsherfey/dnsim.git`
        2. lists branches: `git branch` => (asterisk marks current branch)
        3. create new branch: `git checkout -b dev`
        4. switch branches: `git checkout master` (switch to master branch)
        5. push new branch: `git push -u origin dev`
        6. [make changes to dev]
        7. commit changes to dev: `git commit`
        8. push changes to dev: `git push`
        9. send pull request to merge with master (do this on github)

- Topics for next meeting (Friday 2p)
    0. update on implementation of things today
    1. obtaining currents, etc
    2. data analysis
    3. output data formats
    4. discrete-event simulation
    5. codegen
    6. discuss: unit testing (per function)

