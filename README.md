# artsdata-planet-footlight
Pipelines to load Footlight CMS into Artsdata

This repo's workflow:
1. Downloads data from Footlight CMS to Amazon S3
2. Publishes the artifact (RDF file) to Artsdata Databus

## New Calendar setup
To create a workflow for a new Footlight CMS calendar:
1. Create a repository variable with the ID of the CMS calendar (makes it easier to read in YAML)
2. Create a new YAML workflow by copying an existing one
    1. Name the file following the file naming conventions using the exact calendar slug
    2. Edit the contents of the YAML workflow by updating the run name and calendar ID.
    3. Set a schedule 
3. Test by manually running the workflow

Here is the list of [workflows](https://github.com/culturecreates/artsdata-planet-footlight/tree/main/.github/workflows).
