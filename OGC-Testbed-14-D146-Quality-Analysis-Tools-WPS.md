This page describes the OGC Testbed-14 D146 Quality Analysis Tools WPS developed by 52°North.

### Implementation
TBD

### Demo Endpoint
The Quality Analysis Tools WPS is deployed here:

[Secured Quality Analysis Tools WPS instance](http://testbed.dev.52north.org/tb14-d146-secured/service/wps)

[Capabilities](http://testbed.dev.52north.org/tb14-d146-secured/service/wps?Request=GetCapabilities&Service=WPS)

Access to the Execute-operation is controlled using OAuth2. To execute the Quality Analysis Tools process, a valid OAuth2 bearer token is required. This need to be send along with the Execute-request via HTTP-POST in the _Authorization_-header.

Example:

| Header| Value|
| ------------- |-------------| 
| Authorization | Bearer eyJ0eXAiOiJKV1QiLCJhbGc ... OJDVcA | 

Example Execute-request:

````
<Execute version="2.0.0" service="WPS" response="document" mode="sync"
	xmlns="http://www.opengis.net/wps/2.0" xmlns:ns="http://www.opengis.net/ows/2.0"
	xmlns:xlin="http://www.w3.org/1999/xlink">
	<ns:Identifier>org.n52.geoprocessing.project.testbed14.gait.GenericGaitToolAlgorithm</ns:Identifier>
	<Input id="input-features">
		<Reference mimeType="application/x-zipped-shp"
			xlin:href="http://geoprocessing.demo.52north.org:8080/data/sample-points-wgs84.zip" />
	</Input>
	<Output id="attribution-errors" mimeType="application/zip"
		transmission="reference" />
	<Output id="condition-reports" mimeType="application/zip"
		transmission="reference" />
</Execute>
````

Example Execute-response:

````
<?xml version="1.0" encoding="UTF-8"?>
<wps:Result xmlns:wps="http://www.opengis.net/wps/2.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xlin="http://www.w3.org/1999/xlink" xsi:schemaLocation="http://www.opengis.net/wps/2.0 http://schemas.opengis.net/wps/2.0/wps.xsd">
    <wps:JobID>c019dc04-62dc-40a8-b025-8d2595c8ac5a</wps:JobID>
    <wps:Output id="attribution-errors">
        <wps:Reference mimeType="application/zip" xlin:href="https://testbed.dev.52north.org/tb14-d146-secured/service/wps?request=GetOutput&amp;version=2.0.0&amp;service=WPS&amp;id=c019dc04-62dc-40a8-b025-8d2595c8ac5aattribution-errors.46ac6011-b349-48f9-b368-2f0d2be4ac22"/>
    </wps:Output>
    <wps:Output id="condition-reports">
        <wps:Reference mimeType="application/zip" xlin:href="https://testbed.dev.52north.org/tb14-d146-secured/service/wps?request=GetOutput&amp;version=2.0.0&amp;service=WPS&amp;id=c019dc04-62dc-40a8-b025-8d2595c8ac5acondition-reports.9ed56f86-b3fc-4b35-8b26-105d690b986e"/>
    </wps:Output>
</wps:Result>
````

