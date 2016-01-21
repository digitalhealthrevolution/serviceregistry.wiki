```xml
<application 
  xmlns="http://wadl.dev.java.net/2009/02" 
  xmlns:prefix1="common.serviceregistry.service.dsp.vtt.fi" 
  xmlns:prefix10="common.serviceframework.dsp.vtt.fi" 
  xmlns:prefix2="description.common.serviceregistry.service.dsp.vtt.fi" 
  xmlns:prefix6="instance.common.serviceregistry.service.dsp.vtt.fi" 
  xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <grammars>
    <xs:schema attributeFormDefault="unqualified" elementFormDefault="unqualified" 
      targetNamespace="description.common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:ns1="data.common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:ns2="common.serviceframework.dsp.vtt.fi" 
      xmlns:tns="description.common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:xs="http://www.w3.org/2001/XMLSchema">
      <xs:import namespace="data.common.serviceregistry.service.dsp.vtt.fi"/>
      <xs:import namespace="common.serviceframework.dsp.vtt.fi"/>
      <xs:complexType name="Dependency">
        <xs:sequence>
          <xs:element name="dependencyId" type="xs:string"/>
          <xs:element name="dependsOnServiceId" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="UserFeedback">
        <xs:sequence>
          <xs:element name="userFeedbackId" type="xs:string"/>
          <xs:element name="providedByUserId" type="xs:string"/>
          <xs:element name="feedback" type="xs:string"/>
          <xs:element name="userRating" type="xs:int"/>
          <xs:element name="createdOnDate" type="xs:long"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="TechnicalServiceDescription">
        <xs:sequence>
          <xs:element name="technicalDescriptionId" type="xs:string"/>
          <xs:element name="technicalDescriptionURI" type="xs:string"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="implementedByServiceInstanceId" nillable="true" type="xs:string"/>
          <xs:element name="technicalServiceAccessProtocol" type="xs:string"/>
          <xs:element name="technicalDescriptionFormat" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="HumanReadableDescription">
        <xs:sequence>
          <xs:element name="humanReadableDescriptionURI" type="xs:string"/>
          <xs:element name="humanReadableDescription" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="ServiceDescription">
        <xs:sequence>
          <xs:element name="serviceDescriptionTitle" type="xs:string"/>
          <xs:element name="serviceDescriptionVersion" type="xs:string"/>
          <xs:element name="serviceIconURI" type="xs:string"/>
          <xs:element name="maturity" type="xs:string"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="keywords" nillable="true" type="xs:string"/>
          <xs:element name="serviceProviderId" type="xs:string"/>
          <xs:element name="createdOnDate" type="xs:long"/>
          <xs:element name="modifiedOnDate" type="xs:long"/>
          <xs:element name="modifiedByUserId" type="xs:string"/>
          <xs:element name="createdByUserId" type="xs:string"/>
          <xs:element name="ownerGroup" type="xs:string"/>
          <xs:element name="AvailabilityDeclaration" type="tns:AvailabilityDeclaration"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="Dependency" type="tns:Dependency"/>
          <xs:element name="HumanReadableDescription" type="tns:HumanReadableDescription"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="TechnicalServiceDescription" type="tns:TechnicalServiceDescription"/>
          <xs:element name="UserRating" type="tns:UserRating"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="UserFeedback" type="tns:UserFeedback"/>
          <xs:element maxOccurs="unbounded" name="ServiceDataDescription" type="ns1:ServiceDataDescription"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="AvailabilityDeclaration">
        <xs:sequence>
          <xs:element name="declaredAvailability" type="ns2:ServiceAvailability"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="UserRating">
        <xs:sequence>
          <xs:element name="rating" type="xs:int"/>
        </xs:sequence>
      </xs:complexType>
      <xs:element name="Dependency" type="tns:Dependency"/>
      <xs:element name="UserFeedback" type="tns:UserFeedback"/>
      <xs:element name="TechnicalServiceDescription" type="tns:TechnicalServiceDescription"/>
      <xs:element name="HumanReadableDescription" type="tns:HumanReadableDescription"/>
      <xs:element name="ServiceDescription" type="tns:ServiceDescription"/>
    </xs:schema>
    <xs:schema attributeFormDefault="unqualified" elementFormDefault="unqualified" 
      targetNamespace="data.common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:tns="data.common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:xs="http://www.w3.org/2001/XMLSchema">
      <xs:complexType name="ServiceDataDescription">
        <xs:sequence>
          <xs:element name="dataDescriptionId" type="xs:string"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="dataset" nillable="true" type="tns:Dataset"/>
          <xs:element name="description" type="xs:string"/>
          <xs:element name="schemaId" type="xs:string"/>
          <xs:element name="serviceDataDescriptionUri" type="xs:string"/>
          <xs:element name="serviceSchema" type="xs:string"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="subject" nillable="true" type="xs:string"/>
          <xs:element name="taxonomy" type="xs:string"/>
          <xs:element name="title" type="xs:string"/>
          <xs:element name="issued" type="xs:long"/>
          <xs:element name="modified" type="xs:long"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="Dataset">
        <xs:sequence>
          <xs:element name="datasetId" type="xs:string"/>
          <xs:element name="accrualPeriodicity" type="xs:string"/>
          <xs:element name="contactPoint" type="xs:string"/>
          <xs:element name="description" type="xs:string"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="distribution" nillable="true" type="tns:Distribution"/>
          <xs:element name="issued" type="xs:long"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="keyword" nillable="true" type="xs:string"/>
          <xs:element name="language" type="xs:string"/>
          <xs:element name="modified" type="xs:long"/>
          <xs:element name="publisher" type="xs:string"/>
          <xs:element name="serviceDataType" type="xs:string"/>
          <xs:element name="spatial" type="xs:string"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="structure" nillable="true" type="tns:DataStructureSpecification"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="subject" nillable="true" type="xs:string"/>
          <xs:element name="temporal" type="xs:string"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="theme" nillable="true" type="xs:string"/>
          <xs:element name="title" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="Distribution">
        <xs:sequence>
          <xs:element name="accessURL" type="xs:string"/>
          <xs:element name="distributionId" type="xs:string"/>
          <xs:element name="downloadURL" type="xs:string"/>
          <xs:element name="format" type="xs:string"/>
          <xs:element name="issued" type="xs:long"/>
          <xs:element name="modified" type="xs:long"/>
          <xs:element name="rights" type="xs:string"/>
          <xs:element name="technicalDescriptionURI" type="xs:string"/>
          <xs:element name="title" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="DataStructureSpecification">
        <xs:sequence>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="component" nillable="true" type="tns:ComponentSpecification"/>
          <xs:element name="dataStructureDefinitionId" type="xs:string"/>
          <xs:element name="description" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="ComponentSpecification">
        <xs:sequence>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="componentProperty" nillable="true" type="tns:ComponentProperty"/>
          <xs:element name="componentRequired" type="xs:boolean"/>
          <xs:element name="componentSpecificationId" type="xs:string"/>
          <xs:element name="label" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="ComponentProperty">
        <xs:sequence>
          <xs:element name="codeList" type="xs:string"/>
          <xs:element name="componentPropertyId" type="xs:string"/>
          <xs:element name="concept" type="xs:string"/>
          <xs:element name="label" type="xs:string"/>
          <xs:element name="range" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
    </xs:schema>
    <xs:schema attributeFormDefault="unqualified" elementFormDefault="unqualified" 
      targetNamespace="common.serviceframework.dsp.vtt.fi" 
      xmlns="common.serviceframework.dsp.vtt.fi" 
      xmlns:xs="http://www.w3.org/2001/XMLSchema">
      <xs:complexType name="Binding">
        <xs:sequence>
          <xs:element name="bindingId" type="xs:string"/>
          <xs:element name="boundByServiceId" type="xs:string"/>
          <xs:element name="boundByServiceInstanceId" type="xs:string"/>
          <xs:element name="requestedByUserId" type="xs:string"/>
          <xs:element name="authorizedByUserId" type="xs:string"/>
          <xs:element name="requestedOnDate" type="xs:long"/>
          <xs:element name="modifiedOnDate" type="xs:long"/>
          <xs:element name="statusRequested" type="xs:boolean"/>
          <xs:element name="statusAuthorized" type="xs:boolean"/>
          <xs:element name="statusPending" type="xs:boolean"/>
          <xs:element name="statusActive" type="xs:boolean"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="ServiceAvailability">
        <xs:sequence>
          <xs:element name="averageExecutionTime" type="xs:int"/>
          <xs:element name="averageLatency" type="xs:int"/>
          <xs:element name="maxResponseTime" type="xs:int"/>
          <xs:element name="averageGoodput" type="xs:int"/>
          <xs:element name="timeStamp" type="xs:long"/>
          <xs:element name="uptimeHours" type="xs:long"/>
          <xs:element name="serviceActive" type="xs:boolean"/>
        </xs:sequence>
      </xs:complexType>
      <xs:element name="ServiceAvailability" type="ServiceAvailability"/>
      <xs:element name="Binding" type="Binding"/>
    </xs:schema>
    <xs:schema attributeFormDefault="unqualified" elementFormDefault="unqualified" 
      targetNamespace="common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:ns1="instance.common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:ns2="description.common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:tns="common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:xs="http://www.w3.org/2001/XMLSchema">
      <xs:import namespace="instance.common.serviceregistry.service.dsp.vtt.fi"/>
      <xs:import namespace="description.common.serviceregistry.service.dsp.vtt.fi"/>
      <xs:complexType name="UserGroup">
        <xs:sequence>
          <xs:element name="userGroupId" type="xs:string"/>
          <xs:element name="createdByUserId" type="xs:string"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="serviceRegistryEntryId" nillable="true" type="xs:string"/>
          <xs:element name="description" type="xs:string"/>
          <xs:element name="name" type="xs:string"/>
          <xs:element maxOccurs="unbounded" name="GroupRole" type="tns:GroupRole"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="GroupRole">
        <xs:sequence>
          <xs:element name="accessRights" type="xs:string"/>
          <xs:element name="userId" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="ServiceRegistryEntry">
        <xs:sequence>
          <xs:element name="serviceId" type="xs:string"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="ServiceInstance" type="ns1:ServiceInstance"/>
          <xs:element name="ServiceDescription" type="ns2:ServiceDescription"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="UserProfile">
        <xs:sequence>
          <xs:element name="userId" type="xs:string"/>
          <xs:element name="screenName" type="xs:string"/>
          <xs:element name="email" type="xs:string"/>
          <xs:element name="secondaryEmail" type="xs:string"/>
          <xs:element name="firstName" type="xs:string"/>
          <xs:element name="middleNames" type="xs:string"/>
          <xs:element name="lastName" type="xs:string"/>
          <xs:element name="countryCode" type="xs:string"/>
          <xs:element name="preferredLanguage" type="xs:string"/>
          <xs:element name="organization" type="xs:string"/>
          <xs:element name="organizationalUnit" type="xs:string"/>
          <xs:element name="telephone" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="serviceRegistryLogEntry">
        <xs:sequence>
          <xs:element minOccurs="0" name="hostingInstanceId" type="xs:string"/>
          <xs:element minOccurs="0" name="hostingServiceId" type="xs:string"/>
          <xs:element minOccurs="0" name="request" type="xs:string"/>
          <xs:element minOccurs="0" name="requestingInstanceId" type="xs:string"/>
          <xs:element minOccurs="0" name="requestingServiceId" type="xs:string"/>
          <xs:element minOccurs="0" name="timeSpent" type="xs:string"/>
          <xs:element minOccurs="0" name="timeStamp" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:element name="ServiceRegistryEntry" type="tns:ServiceRegistryEntry"/>
      <xs:element name="UserGroup" type="tns:UserGroup"/>
      <xs:element name="UserProfile" type="tns:UserProfile"/>
    </xs:schema>
    <xs:schema attributeFormDefault="unqualified" elementFormDefault="unqualified" 
      targetNamespace="instance.common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:ns1="common.serviceframework.dsp.vtt.fi" 
      xmlns:tns="instance.common.serviceregistry.service.dsp.vtt.fi" 
      xmlns:xs="http://www.w3.org/2001/XMLSchema">
      <xs:import namespace="common.serviceframework.dsp.vtt.fi"/>
      <xs:complexType name="ServiceInstance">
        <xs:sequence>
          <xs:element name="serviceInstanceId" type="xs:string"/>
          <xs:element name="serviceInstanceTitle" type="xs:string"/>
          <xs:element name="hostingEntity" type="xs:string"/>
          <xs:element name="serviceInstanceVersion" type="xs:string"/>
          <xs:element name="createdOnDate" type="xs:long"/>
          <xs:element name="modifiedOnDate" type="xs:long"/>
          <xs:element name="createdByUserId" type="xs:string"/>
          <xs:element name="modifiedByUserId" type="xs:string"/>
          <xs:element name="ServiceAccessEndPoint" type="tns:ServiceAccessEndPoint"/>
          <xs:element name="BindingRequestEndPoint" type="tns:BindingRequestEndPoint"/>
          <xs:element name="AvailabilityRequestEndPoint" type="tns:AvailabilityRequestEndPoint"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="ServiceAccessEndPoint">
        <xs:sequence>
          <xs:element name="serviceAccessURI" type="xs:string"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="Binding" type="ns1:Binding"/>
          <xs:element name="Availability" type="tns:Availability"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="Availability">
        <xs:sequence>
          <xs:element name="selfReportedAvailability" type="ns1:ServiceAvailability"/>
          <xs:element name="inspectedAvailability" type="ns1:ServiceAvailability"/>
          <xs:element maxOccurs="unbounded" minOccurs="0" name="ServiceParameter" type="tns:ServiceParameter"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="ServiceParameter">
        <xs:sequence>
          <xs:element name="serviceParameterKey" type="xs:string"/>
          <xs:element name="serviceParameterValue" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="BindingRequestEndPoint">
        <xs:sequence>
          <xs:element name="bindingRequestURI" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:complexType name="AvailabilityRequestEndPoint">
        <xs:sequence>
          <xs:element name="availabilityRequestURI" type="xs:string"/>
        </xs:sequence>
      </xs:complexType>
      <xs:element name="ServiceInstance" type="tns:ServiceInstance"/>
      <xs:element name="Availability" type="tns:Availability"/>
      <xs:element name="BindingRequestEndPoint" type="tns:BindingRequestEndPoint"/>
      <xs:element name="ServiceAccessEndPoint" type="tns:ServiceAccessEndPoint"/>
      <xs:element name="AvailabilityRequestEndPoint" type="tns:AvailabilityRequestEndPoint"/>
    </xs:schema>
  </grammars>
  <resources base="http://localhost:8080/serviceregistry-roa-1.0-beta.1/">
    <resource path="/">
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="text/html">
            <param name="result" style="plain" type="xs:string"/>
          </representation>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations">
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="POST">
        <request>
          <representation element="prefix1:ServiceRegistryEntry" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}">
      <param name="serviceid" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix1:ServiceRegistryEntry" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/servicedescription">
      <param name="serviceid" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix2:ServiceDescription" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/servicedescription/humanreadabledescription">
      <param name="serviceid" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix2:HumanReadableDescription" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/servicedescription/technicaldescriptions">
      <param name="serviceid" style="template" type="xs:string"/>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="POST">
        <request>
          <representation element="prefix2:TechnicalServiceDescription" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/servicedescription/technicaldescriptions/{technicaldescriptionid}">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="technicaldescriptionid" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/servicedescription/dependencies/{dependencyid}">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="dependencyid" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix2:Dependency" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/servicedescription/dependencies">
      <param name="serviceid" style="template" type="xs:string"/>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="POST">
        <request>
          <representation element="prefix2:Dependency" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances">
      <param name="serviceid" style="template" type="xs:string"/>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="POST">
        <request>
          <representation element="prefix6:ServiceInstance" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <resource path="/authoredby/{userid}">
        <param name="serviceid" style="template" type="xs:string"/>
        <param name="userid" style="template" type="xs:string"/>
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances/{serviceinstance_id}">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="serviceinstance_id" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix6:ServiceInstance" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances/{serviceinstance_id}/availabilityendpoint">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="serviceinstance_id" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix6:AvailabilityRequestEndPoint" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances/{serviceinstance_id}/bindingendpoint">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="serviceinstance_id" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix6:BindingRequestEndPoint" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances/{serviceinstance_id}/serviceaccessendpoint">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="serviceinstance_id" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix6:ServiceAccessEndPoint" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances/{serviceinstance_id}/serviceaccessendpoint/bindings">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="serviceinstance_id" style="template" type="xs:string"/>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="POST">
        <request>
          <representation element="prefix10:Binding" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances/{serviceinstance_id}/serviceaccessendpoint/bindings/{bindingid}">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="serviceinstance_id" style="template" type="xs:string"/>
      <param name="bindingid" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix10:Binding" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <resource path="/grant/{grantAccess}/verification/{verificationCode}">
        <param name="serviceid" style="template" type="xs:string"/>
        <param name="serviceinstance_id" style="template" type="xs:string"/>
        <param name="bindingid" style="template" type="xs:string"/>
        <param name="grantAccess" style="template" type="xs:boolean"/>
        <param name="verificationCode" style="template" type="xs:string"/>
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/octet-stream"/>
          </response>
        </method>
      </resource>
      <resource path="/key">
        <param name="serviceid" style="template" type="xs:string"/>
        <param name="serviceinstance_id" style="template" type="xs:string"/>
        <param name="bindingid" style="template" type="xs:string"/>
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/octet-stream"/>
          </response>
        </method>
      </resource>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/servicedescription/userfeedbacks">
      <param name="serviceid" style="template" type="xs:string"/>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="POST">
        <request>
          <representation element="prefix2:UserFeedback" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/servicedescription/userfeedbacks/{userfeedbackid}">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="userfeedbackid" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix2:UserFeedback" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances/{serviceinstance_id}/serviceaccessendpoint/availability/inspected">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="serviceinstance_id" style="template" type="xs:string"/>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances/{serviceinstance_id}/serviceaccessendpoint/availability/selfreported">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="serviceinstance_id" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix10:ServiceAvailability" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/users">
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="POST">
        <request>
          <representation element="prefix1:UserProfile" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/users/{userprofileid}">
      <param name="userprofileid" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation element="prefix1:UserProfile" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances/{serviceinstance_id}/serviceaccessendpoint/availability">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="serviceinstance_id" style="template" type="xs:string"/>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <resource path="/inspected">
        <param name="serviceid" style="template" type="xs:string"/>
        <param name="serviceinstance_id" style="template" type="xs:string"/>
        <method name="PUT">
          <request>
            <representation element="prefix6:Availability" mediaType="application/xml"/>
            <representation mediaType="application/json"/>
          </request>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
      <resource path="/selfreported">
        <param name="serviceid" style="template" type="xs:string"/>
        <param name="serviceinstance_id" style="template" type="xs:string"/>
        <method name="PUT">
          <request>
            <representation element="prefix6:Availability" mediaType="application/xml"/>
            <representation mediaType="application/json"/>
          </request>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
    </resource>
    <resource path="/resourcedirectory/v1/usergroups/{usergroupid}">
      <param name="usergroupid" style="template" type="xs:string"/>
      <method name="DELETE">
        <request/>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="PUT">
        <request>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <resource path="/servicesingroup">
        <param name="usergroupid" style="template" type="xs:string"/>
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
    </resource>
    <resource path="/resourcedirectory/v1/usergroups">
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
      <method name="POST">
        <request>
          <representation element="prefix1:UserGroup" mediaType="application/xml"/>
          <representation mediaType="application/json"/>
        </request>
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/usergroups/user/{userprofileid}">
      <param name="userprofileid" style="template" type="xs:string"/>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/bindings/search">
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <resource path="/all">
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
      <resource path="/authorizedby/{userid}">
        <param name="userid" style="template" type="xs:string"/>
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
      <resource path="/requestedby/{userid}">
        <param name="userid" style="template" type="xs:string"/>
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
    </resource>
    <resource path="/resourcedirectory/v1/users/search">
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <method name="OPTIONS">
        <response>
          <representation mediaType="application/octet-stream"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/search">
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <resource path="/bindings">
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
      <resource path="/listbytitle/{servicetitle}">
        <param name="servicetitle" style="template" type="xs:string"/>
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
      <resource path="/map">
        <method name="GET">
          <response>
            <representation mediaType="text/plain"/>
          </response>
        </method>
      </resource>
    </resource>
    <resource path="/resourcedirectory/v1/serviceinstances/search">
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/technicaldescriptions/search">
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/serviceregistrations/{serviceid}/serviceinstances/{serviceinstance_id}/outgoingbindings">
      <param name="serviceid" style="template" type="xs:string"/>
      <param name="serviceinstance_id" style="template" type="xs:string"/>
      <method name="GET">
        <request/>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
    </resource>
    <resource path="/resourcedirectory/v1/logs">
      <method name="POST">
        <request>
          <representation mediaType="application/octet-stream"/>
        </request>
        <response>
          <representation mediaType="application/json"/>
        </response>
      </method>
      <resource path="/service/{serviceid}/instance/{instanceid}">
        <param name="serviceid" style="template" type="xs:string"/>
        <param name="instanceid" style="template" type="xs:string"/>
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
      <resource path="/service/{serviceid}/instance/{instanceid}/timestart/{timestart}/timeend/{timeend}">
        <param name="serviceid" style="template" type="xs:string"/>
        <param name="instanceid" style="template" type="xs:string"/>
        <param name="timestart" style="template" type="xs:string"/>
        <param name="timeend" style="template" type="xs:string"/>
        <method name="GET">
          <request/>
          <response>
            <representation mediaType="application/json"/>
          </response>
        </method>
      </resource>
    </resource>
  </resources>
</application>
```