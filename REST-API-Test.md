== DAMS 4 REST API Implementation ==
{|
"!Status !! Method !! REST URI !! Name !! Parameters !! Response Codes !! Description
|-"
"|Not Implemented || GET || /client/authorize || clientAuthorize || <br/>  ||  <br/>
|-"
"|Working || GET || /client/info || clientInfo || ip, user, format=html/json/xml || 200, 500
|-"
"|Working || GET || /collections || collectionListAll || ts, format=html/json/xml || 200, 500
|-"
"|Working || GET || /collections/'''oid''' || collectionListObjects || ts, format=html/json/xml || 200, 404, 500
|-"
"|Working || GET || /collections/'''oid'''/count || collectionCount || ts, format=html/json/xml || 200, 404, 500
|-"
"|Not Implemented || GET || /collections/'''oid'''/embargo || collectionEmbargo || <br/>  ||  <br/>
|-"
"|Working || GET || /collections/'''oid'''/files || collectionFiles || ts, format=html/json/xml || 200, 404, 500
|-"
"|Working || GET || /events || eventsListAll || es, format=html/json/xml || 200, 500
|-"
"|Working || GET || /events/'''oid''' || objectShow || es, format=nt/rdf || 200, 400, 404, 500
|-"
"|Working || GET || /files/'''oid'''/'''fid'''/characterize<br/>/files/'''oid'''/'''cid'''/'''fid'''/characterize || fileCharacterize || fs || <br/> 
|-"
"|Working || POST || /files/'''oid'''/'''fid'''/characterize<br/>/files/'''oid'''/'''cid'''/'''fid'''/characterize || fileCharacterize || fs, ts || <br/> 
|-"
"|Working || PUT || /files/'''oid'''/'''fid'''/characterize<br/>/files/'''oid'''/'''cid'''/'''fid'''/characterize || fileCharacterize || fs, ts || <br/> 
|-"
"|Working || POST || /files/'''oid'''/'''fid'''/derivatives<br/>/files/'''oid'''/'''cid'''/'''fid'''/derivatives || fileDerivatives ||  <br/> ||  <br/>
|-"
"|Working || PUT || /files/'''oid'''/'''fid'''/derivatives<br/>/files/'''oid'''/'''cid'''/'''fid'''/derivatives || fileDerivatives ||  <br/> ||  <br/>
|-"
"|Working || GET || /files/'''oid'''/'''fid'''/exists<br/>/files/'''oid'''/'''cid'''/'''fid'''/exists || fileExists || fs, format=html/json/xml || 200, 404, 500
|-"
"|Working || GET || /files/'''oid'''/'''fid'''/fixity<br/>/files/'''oid'''/'''cid'''/'''fid'''/fixity || fileFixity ||  <br/> || <br/> 
|-"
"|Working || GET || /files/'''oid'''/'''fid'''<br/>/files/'''oid'''/'''cid'''/'''fid''' || fileShow || fs, download, name || <br/> 
|-"
"|Working || POST || /files/'''oid'''/'''fid'''<br/>/files/'''oid'''/'''cid'''/'''fid''' || fileUpload || fs, ts, format=html/json/xml, FILE || 200, 201, 400, 500
|-"
"|Working || PUT || /files/'''oid'''/'''fid'''<br/>/files/'''oid'''/'''cid'''/'''fid''' || fileUpload || fs, ts, FILE || 200, 400, 403, 500, 502
|-"
"|Working || DELETE || /files/'''oid'''/'''fid'''<br/>/files/'''oid'''/'''cid'''/'''fid''' || fileDelete || fs, ts, format=html/json/xml || 200, 400, 403, 500
|-"
"|Working || GET || /index || indexSearch || fs, format=curator/grid, xsl, profile, v.template, SOLR || 200, 500
|-"
"|Working || POST || /index || indexUpdate || id*, fs, ts, format=html/json/xml || 200, 400, 500
|-"
"|Working || DELETE || /index || indexDelete || id*, ts, format=html/json/xml || 200, 400, 500
|-"
"|Working || POST || /next_id || identifierCreate || name, count, format=html/json/xml || 200, 500
|-"
"|Working || GET || /objects || objectsListAll || ts, format=html/json/xml || 200, 500
|-"
"|Working || GET || /objects/'''oid''' || objectShow || ts, format=nt/xml || 200, 400, 404, 500
|-"
"|Working || POST || /objects/'''oid''' || objectCreate || ts, adds, format=html/json/xm, FILE || 200, 201, 400, 403, 500
|-"
"|Working || PUT || /objects/'''oid''' || objectUpdate || ts, adds, updates, delete, format=html/json/xml, mode=all, FILE || 200, 400, 403, 500
|-"
"|Working || DELETE || /objects/'''oid''' || objectDelete || ts, format=html/json/xml || 200, 400, 500
|-"
"|Working || GET || /objects/'''oid'''/exists || objectExists || ts, format=html/json/xml || 200, 404, 500
|-"
"|Working || GET || /objects/'''oid'''/export || objectShow || ts, format=nt/xml || 200, 400, 404, 500
|-"
"|Working || GET || /objects/'''oid'''/files || objectListFiles || format=html/json/xml || 200, 404, 500
|-"
"|Working || POST || /objects/'''oid'''/index || indexUpdate || ts, format=html/json/xml || 200, 400, 500
|-"
"|Working || DELETE || /objects/'''oid'''/index || indexDelete || ts, format=html/json/xml || 200, 400, 500
|-"
"|Working || DELETE || /objects/'''oid'''/selective<br/>/objects/'''oid'''/'''cid'''/selective || selectiveDelete || predicate*, ts, format=html/json/xml || 200, 400, 500
|-"
"|Working || GET || /objects/'''oid'''/transform || objectTransform || xsl, ts, recursive || 200, 400, 404, 500
|-"
"|Working || POST || /objects/'''oid'''/transform || objectTransform || xsl, dest, ts, fs, recursive || 200, 400, 404, 500
|-"
"|Not Implemented || GET || /objects/'''oid'''/validate || objectValidate ||  <br/> ||  <br/>
|-"
"|Working || POST || /queue || indexQueue || id*, ts, format=html/json/xml || 200, 400, 500
|-"
"|Working || DELETE || /queue || indexQueue || id*, ts, format=html/json/xml || 200, 400, 500
|-"
"|Working || GET || /system/config || config || format=html/json/xml || 200, 500
|-"
"|Working || GET || /system/filestores || list || format=html/json/xml || 200, 500
|-"
"|Working || GET || /system/info || systemInfo || format=html/json/xml || 200, 500
|-"
"|Working || GET || /system/predicates || predicateList || format=html/json/xml || 200, 500
|-"
"|Working || GET || /system/triplestores || list || format=html/json/xml || 200, 500
|-"
"|Working || GET || /system/version || <br/> || format=html/json/xml || 200, 500
|-"
"|Working || GET || /units || unitListAll || ts, format=html/json/xml || 200, 500
|-"
"|Working || GET || /units/'''oid''' || unitListObjects || ts, format=html/json/xml || 200, 404, 500
|-"
"|Working || GET || /units/'''oid'''/count || unitCount || ts, format=html/json/xml || 200, 404, 500
|-"
"|Not Implemented || GET || /units/'''oid'''/embargo || unitEmbargo ||  <br/> || <br/> 
|-"
"|Working || GET || /units/'''oid'''/files || unitFiles || ts, format=html/json/xml || 200, 404, 500
|-"
|}
== Status Codes ==
{|
"!Code !! Description !! Notes
|-"
"|200 || OK || Success, object/file exists
|-"
"|201 || Created || File/object created successfully
|-"
"|400 || Bad Request || Missing required parameters, not multipart request
|-"
"|403 || Forbidden || Deleting non-existing file, using POST to update or PUT to create
|-"
"|404 || Not Found || Object/file does not exist
|-"
"|500 || Internal Error || Other errors
|-"
"|502 || Unavailable || Too many uploads
|-"
|}
== Fedora REST API ==
{|
"!Status !! Method !! REST URI !! Description
|-"
"|Working || GET || /describe || Describe repository 
|-"
"|Not Implemented || GET || /objects || Basic search 
|-"
"|Working || GET || /objects/'''oid''' || Object profile 
|-"
"|Working || POST || /objects/'''oid''' || Create new object 
|-"
"|Working || PUT || /objects/'''oid''' || Update object metadata 
|-"
"|Working || DELETE || /objects/'''oid''' || Delete object 
|-"
"|Working || GET || /objects/'''oid'''/datastreams || List files 
|-"
"|Working || GET || /objects/'''oid'''/datastreams/'''fid''' || File metadata 
|-"
"|Working || POST || /objects/'''oid'''/datastreams/'''fid''' || Create new file 
|-"
"|Working || PUT || /objects/'''oid'''/datastreams/'''fid''' || Update file 
|-"
"|Working || DELETE || /objects/'''oid'''/datastreams/'''fid''' || Delete file
|-"
"|Working || GET || /objects/'''oid'''/datastreams/'''fid'''/content || Download file 
|-"
"|Not Implemented || GET || /objects/'''oid'''/datastreams/'''fid'''/history || File history 
|-"
"|Not Implemented || GET || /objects/'''oid'''/datastreams/'''fid'''/relationships || Relationship metadata 
|-"
"|Not Implemented || GET || /objects/'''oid'''/export || Object metadata, with links 
|-"
"|Not Implemented || GET || /objects/'''oid'''/objectXML || Object metadata 
|-"
"|Not Implemented || DELETE || /objects/'''oid'''/relationships || Delete relationship
|-"
"|Not Implemented || POST || /objects/'''oid'''/relationships/new || Create new relationship 
|-"
"|Not Implemented || GET || /objects/'''oid'''/validate || Validate object (checksums?) 
|-"
"|Not Implemented || GET || /objects/'''oid'''/versions || List versions 
|-"
"|Working || POST || /objects/nextPID || Create new identifier 
|-"
"|Working || GET || /system/config || Reload configuration files and recompile XSL stylesheets
|-"
|}