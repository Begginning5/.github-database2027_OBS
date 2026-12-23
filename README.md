# .github-database2027_OBS
Tutorial on Workflows

Intentions:
Develop familiarity with MongoDB 
Develop a searchable DB In 5th normal form 
==============================================================================
ToDo:
> Work through Mongo Tutorial.
> Make A workflows file. 
> published Docker container image on Docker Hub.
> The action.yml file used to provide metadata for the action.  
  > You can use the actions to perform tasks in your repository.  If you're making a custom action, it will require a metadata file that uses YAML syntax.
  > (Group) name, author, description, inputs.  
==============================================================================
******************************************************************************
==============================================================================
## General Notes
> * #### <ul>Using SHAs
    - More reliable version control. SHA value associated with the version of the action.  SHAs are immutable and therefore more reliable than tags or branches.  
> * #### <ul>Using branches
    - Specifying a target branch for the action means it will always run the version currently on that branch.  (Ex: steps> - uses: actions/javascript-action@main
> * #### <ul>Using inputs and outputs with an action</ul>
    - the action.yml = the "inputs" keyword defines a required input called filepath, and includes a default value that will be used if none is specified.  
    - the action.yml = the "outputs" keyword defines an output called results-file, which tells you where to locate the results. 
    - example:
-------------------------------------------------------
    name: "Example"
    description: "Receives file and generates output"
    inputs: 
      file-path: #.id of input 
      description: "Path to test script"
      required: true
      default: "test-file.js"
    outputs: 
      results-file: # id of output
        description: "Path to results file"
    ---------------------------------------------------
