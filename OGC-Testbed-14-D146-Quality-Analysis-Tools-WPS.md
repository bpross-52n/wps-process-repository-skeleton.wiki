This page describes the OGC Testbed-14 D146 Quality Analysis Tools WPS developed by 52°North.

### Implementation

The component was implemented as an extension for the 52°North WPS 4.0. The code can be found in this repository in the project/testbed14/D146 branch.

The following image shows the high-level architecture of the component:

![](https://github.com/bpross-52n/D026-Workflow_Engineering_Report/blob/qatools/images/TB14-D146.png)

The following sequence of steps is performed, including an initial security check:

![](https://github.com/bpross-52n/D026-Workflow_Engineering_Report/blob/qatools/images/D146%20Sequence.png)

### Demo Endpoint
The Quality Analysis Tools WPS is deployed here:

[Secured Quality Analysis Tools WPS instance](http://testbed.dev.52north.org/tb14-d146-secured/service/wps)

[Capabilities](http://testbed.dev.52north.org/tb14-d146-secured/service/wps?Request=GetCapabilities&Service=WPS)

Access to the Execute-operation is controlled using OAuth2. To execute the Quality Analysis Tools process, a valid OAuth2 bearer token is required. This need to be send along with the Execute-request via HTTP-POST in the _Authorization_-header.

Example:

| Header| Value|
| ------------- |-------------| 
| Authorization | Bearer 9dd58ddf-...6e6aae87 | 

Example Execute-request:

````
<?xml version="1.0" encoding="UTF-8"?>
<Execute version="2.0.0" service="WPS" response="document" mode="sync"
  xmlns="http://www.opengis.net/wps/2.0" xmlns:ns="http://www.opengis.net/ows/2.0"
  xmlns:xlin="http://www.w3.org/1999/xlink">
  <ns:Identifier>org.n52.geoprocessing.project.testbed14.gait.GenericGaitToolAlgorithm</ns:Identifier>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:AgricultureSrf&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:CultureSrf&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:FacilitySrf&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:HydrographySrf&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:InformationPnt&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:RecreationSrf&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:SettlementSrf&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:StructurePnt&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:StructureSrf&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:TransportationGroundCrv&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:TransportationGroundSrf&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:UtilityInfrastructureSrf&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:o2s_A&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:o2s_L&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Input id="input-features">
    <Reference mimeType="application/x-zipped-shp"
      xlin:href="http://testbed.dev.52north.org:80/tb14-d132-secured/service/wfs?service=WFS&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=tb14:o2s_P&amp;outputFormat=SHAPE-ZIP" />
  </Input>
  <Output id="attribution-errors" mimeType="application/zip"
    transmission="reference" />
  <Output id="condition-reports" mimeType="application/zip"
    transmission="reference" />
  <Output id="QACR_file" mimeType="application/msword"
    transmission="reference" />
  <Output id="consolidated1LN" mimeType="application/x-zipped-shp"
    transmission="reference" />
</Execute>
````

Example Execute-response:

````
<?xml version="1.0" encoding="UTF-8"?>
<wps:Result xmlns:wps="http://www.opengis.net/wps/2.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xlin="http://www.w3.org/1999/xlink" xsi:schemaLocation="http://www.opengis.net/wps/2.0 http://schemas.opengis.net/wps/2.0/wps.xsd">
    <wps:JobID>24b50326-ec1b-48d6-962a-ed36f63c4016</wps:JobID>
    <wps:Output id="attribution-errors">
        <wps:Reference mimeType="application/zip" xlin:href="https://testbed.dev.52north.org/tb14-d146-secured/service/wps?request=GetOutput&amp;version=2.0.0&amp;service=WPS&amp;id=24b50326-ec1b-48d6-962a-ed36f63c4016attribution-errors.1ee6a943-7de7-44c7-afa0-9394c201ddf5"/>
    </wps:Output>
    <wps:Output id="condition-reports">
        <wps:Reference mimeType="application/zip" xlin:href="https://testbed.dev.52north.org/tb14-d146-secured/service/wps?request=GetOutput&amp;version=2.0.0&amp;service=WPS&amp;id=24b50326-ec1b-48d6-962a-ed36f63c4016condition-reports.722eb125-e91b-472a-8d5d-24f041e3a06f"/>
    </wps:Output>
    <wps:Output id="QACR_file">
        <wps:Reference mimeType="application/msword" xlin:href="https://testbed.dev.52north.org/tb14-d146-secured/service/wps?request=GetOutput&amp;version=2.0.0&amp;service=WPS&amp;id=24b50326-ec1b-48d6-962a-ed36f63c4016QACR_file.d4fe3d93-d3d3-4c4e-bd04-a013775639ac"/>
    </wps:Output>
    <wps:Output id="consolidated1LN">
        <wps:Reference mimeType="application/x-zipped-shp" xlin:href="https://testbed.dev.52north.org/tb14-d146-secured/service/wps?request=GetOutput&amp;version=2.0.0&amp;service=WPS&amp;id=24b50326-ec1b-48d6-962a-ed36f63c4016consolidated1LN.3271548d-8ad3-45ef-a0f7-df2dc87de2cd"/>
    </wps:Output>
    <wps:Output id="consolidated1PT">
        <wps:Reference mimeType="application/x-zipped-shp" xlin:href="https://testbed.dev.52north.org/tb14-d146-secured/service/wps?request=GetOutput&amp;version=2.0.0&amp;service=WPS&amp;id=24b50326-ec1b-48d6-962a-ed36f63c4016consolidated1PT.8bcd2aba-ab1c-4a75-a348-eccca537be11"/>
    </wps:Output>
</wps:Result>
````

The following image shows the consolidated line and point features:

![](https://github.com/bpross-52n/D026-Workflow_Engineering_Report/blob/qatools/images/D146-consolidated-features.png)

Condition reports are returned as a Word document, which looks like the following:

![](https://github.com/bpross-52n/D026-Workflow_Engineering_Report/blob/qatools/images/D146-condition-report.png)