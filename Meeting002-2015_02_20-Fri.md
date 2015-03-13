- attending: Salva Ardid, Jason Sherfey, Austin Soplata
- DNSim dev meeting (20-Feb-2015)
- Discussion topics
    0. update on implementation of things
    1. obtaining currents, etc
    2. data analysis
    3. output data formats
    4. discrete-event simulation
         - https://github.com/jsherfey/dnsim/issues/29
    5. codegen
    6. unit testing (per function) - see doc tests below

- update: added new sim_data format. use by setting 'timesurfer_flag' to 0 in runsim()

- for next week:
    - Jason will
        - rename model structure fields (see notes from last time)
        - combine runsim() and simstudy(). note: when merging simstudy() and runsim(), make sure to have an auxcmd field to allow user to set the rand seed
        - change syntax for specifying override parameters
        - note: then, after those changes austin and salva can contribute to dnsim dev more easily. e.g., adding doc tests and generation, hdf5 output, units for variables,
        - also high priority:
            - obtaining currents and other functions of state variables: compute requested functions at end of odefun from state variables (to use C instead of Matlab). return in new dnsim data structure.  possibly resolved: obtaining functions with randomness used during simulation (e.g., Poisson inputs); possible solution: compute Poisson inputs before simulation at start of odefun then return it if requested.
    - Salva will
        - look into how Brian handles units
    - other todo:
        - add option to output new dnsim data structure in json format
        - add link on infinitebrain.org to dnsim wiki on github
        - try removing the AllVariableSizeArrays property in codegen_odefun() and retest holdstim with input/output arguments named the same. if then that produces an error related to variable size arrays, remove the property because it may be concealing issues without being necessary

- automatic doc generation:
    - http://stackoverflow.com/questions/26242145/what-is-the-mathworks-way-to-generate-matlab-html-documentation
    - http://www.artefact.tk/software/matlab/m2html/

- doc tests (unit tests):
    - https://github.com/catch22/doctest-for-matlab
    - https://help.github.com/articles/closing-issues-via-commit-messages/

- simulation-level data analysis:
    - add to batch job#.m:

        ```{matlab}
        load(fname,'model')
        runsim(model,'param',vals)
        [s,r]=system('R func args')
        ```

    - need 3 extra inputs to simstudy()
        1. analysis tool
        2. analysis function
        3. analysis arguments
            - recommendation: 1 argument = output data file name

- discrete-event simulation:
    - example -- integrate-and-fire model
        - need support for conditional statements, example:

        ```{matlab}
        if (V>=Vthresh) { V=Vreset; g=g+b }
        ```

        - in parse_mech_spec():
             - add mech.conditional
             - { condition, response }
        - in buildmodel(): do all substitutions into condition and response
        - in dnsimulator(): fprint after ODE updates:

        ```{matlab}
        sel=var(:,k)>parm % i.e., sel=(condition)
        if any(sel)
            vars(sel,k)=f(vars(sel,:),params) % vars(sel,k)=(response)
        ```

