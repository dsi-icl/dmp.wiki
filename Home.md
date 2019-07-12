things that are not done yet:

- [ ] Query functionality!!!
- [ ] Fine grain permissions
- [ ] Front-end upload field annotations
- [ ] Front-end upload data
- [ ] Export project-specific data in ukbiobank csv format
- [ ] Logging
- [ ] front end upload images
- [ ] testing
- [ ] backone version data -> make versions an array and a field as pointer to the position of current version
           db.getCollection("STUDY").aggregate([
	          { $project: { currentVersion: { $arrayElemAt:  [ "$versionPipeline", "$versionPointer" ] } } }
           ])
- [ ] subscription ui from job collection
- [ ] deleted user should be pulled from project roles
- [ ] version = array.length
- [ ] field tree annotation dialog box
- [ ] field tied to data version
- [ ] ui move version buttons to top
- [ ] delete and create role doesn't update apollo store




__________________________________________________________________
- past jobs -> feed

____________________________________________________________________
When uploading new data:
update study version 
update project id mapping
--------------------------------------------------------------------
future goals:

- [] flexible field tree
- [] college authentication
- [] analyse and store high-dim data
- [] plugins
- [] incremental upload data
- [] Flexible data curation from different study (plugin?) (maybe?)
- [] handling time series 