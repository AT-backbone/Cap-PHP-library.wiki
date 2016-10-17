==infoBlock==

The infoBlock Class initializes the info part of a CAP

The container for all component parts of the info sub-element of the alert message (OPTIONAL)

<source lang="php">
        
  $info->language = "en-US"; // language-COUNTRY Format RFC 3066 Specification: de-DE -> German
  $info->category = array(); // Geo / Met / Safety / Security / Rescue / Fire / Health / Env / Transport / Infra / CBRNE / Other
  $info->event; // The text denoting the type of the subject event of the alert message
  $info->responseType = array(); // Shelter / Evacuate / Prepare / Execute / Avoid / Monitor / Assess / AllClear / None
  $info->urgency; // Immediate / Expected / Future / Past
  $info->severity; // Extreme / Severe / Moderate / Minor / Unknown
  $info->certainty; // Observed / Likely / Possible/ Unlikely / Unknown
  $info->audience; // The text describing the intended audience of the alert message 
  $info->eventCode = array(); // <eventCode>  <valueName>valueName</valueName>  <value>value</value></eventCode>
  $info->effective; // The effective time(oid)                                                      / Form: <yyyy>-<MM>-T<HH>:<mm>:<ss>+<hour>:<min> Offset to UTC 
  $info->onset; // The expected time of the beginning of the subject event of the alert message / Form: <yyyy>-<MM>-T<HH>:<mm>:<ss>+<hour>:<min> Offset to UTC -> 2015-01-08T10:05:02+01:00
  $info->expires; // The expiry time of the information of the alert message                      / Form: <yyyy>-<MM>-T<HH>:<mm>:<ss>+<hour>:<min> Offset to UTC -> 2015-01-08T15:00:13+01:00
  $info->senderName; // The text naming the originator of the alert message  (The human-readable name of the agency or authority issuing this alert.) -> ZAMG Österreich
  $info->headline; // The text headline of the alert message 
  $info->description; // The text describing the subject event of the alert message 
  $info->instruction; // The text describing the recommended action to be taken by recipients of the alert message 
  $info->web; // The identifier of the hyperlink associating additional information with the alert message 
  $info->contact; // The text describing the contact for follow-up and confirmation of the alert message 
  $info->parameter = array(); // A system-specific additional parameter associated with the alert message (as example meteoalarm.eu using it as specific warnings identifier) <parameter>  <valueName>valueName</valueName>  <value>value</value></parameter>
  $info->resource = array();
  $info->area = array();
        
</source>
<source lang="php">
  $info = $alert->addInfo();
</source>

===getLanguage()===

returns the Language

<pre>
The code denoting the language of the info sub-element of the alert message (OPTIONAL)
(1)   Code Values: Natural language identifier per [RFC 3066].
(2)   If not present, an implicit default value of "en-US" SHALL be assumed. 
(3)   A null value in this element SHALL be considered equivalent to “en-US.”
</pre>

<source lang="php">
  $alert->getLanguage();
</source>

===setLanguage($val)===

sets the value of the Language

<pre>
The code denoting the language of the info sub-element of the alert message (OPTIONAL)
(1)   Code Values: Natural language identifier per [RFC 3066].
(2)   If not present, an implicit default value of "en-US" SHALL be assumed. 
(3)   A null value in this element SHALL be considered equivalent to “en-US.”
</pre>

<source lang="php">
  $alert->setLanguage('LANG_RFC_3066');
</source>

===getCategory()===

returns the Category

<pre>
  The code denoting the category of the subject event of the alert message (REQUIRED)
  Geo - Geophysical (inc. landslide)
  Met - Meteorological (inc. flood)
  Safety - General emergency and public safety
  Security - Law enforcement, military, homeland and local/private security
  Rescue - Rescue and recovery
  Fire - Fire suppression and rescue
  Health - Medical and public health
  Env - Pollution and other environmental
  Transport - Public and private transportation
  Infra - Utility, telecommunication, other non-transport infrastructure
  CBRNE – Chemical, Biological, Radiological, Nuclear or High-Yield Explosive threat or attack
  Other - Other events
</pre>
<pre>
(2)   Multiple instances MAY occur within an <info> block.
</pre>

<source lang="php">
  $alert->getCategory();
</source>

===setCategory($val)===

sets the value of the status

This method will return false if not one of thes values is used:
<pre>
  The code denoting the category of the subject event of the alert message (REQUIRED)
  Geo - Geophysical (inc. landslide)
  Met - Meteorological (inc. flood)
  Safety - General emergency and public safety
  Security - Law enforcement, military, homeland and local/private security
  Rescue - Rescue and recovery
  Fire - Fire suppression and rescue
  Health - Medical and public health
  Env - Pollution and other environmental
  Transport - Public and private transportation
  Infra - Utility, telecommunication, other non-transport infrastructure
  CBRNE – Chemical, Biological, Radiological, Nuclear or High-Yield Explosive threat or attack
  Other - Other events
</pre>
<pre>
(2)   Multiple instances MAY occur within an <info> block.
</pre>
<source lang="php">
  $alert->setCategory('POS_VALUE');
</source>

===getEvent()===

returns the Event

<pre>
The text denoting the type of the subject event of the alert message (REQUIRED)
</pre>

<source lang="php">
  $alert->getEvent();
</source>

===setEvent($val)===

sets the value of the Event

<pre>
The text denoting the type of the subject event of the alert message (REQUIRED)
</pre>

<source lang="php">
  $alert->setEvent('EVENT');
</source>

===getResponseType()===

returns the ResponseType

<pre>
The code denoting the type of action recommended for the target audience (OPTIONAL)
(2) Multiple instances MAY occur within an <info> block.
</pre>
<pre>
  Shelter – Take shelter in place or per <instruction>
  Evacuate – Relocate as instructed in the <instruction>
  Prepare – Make preparations per the <instruction>
  Execute – Execute a pre-planned activity identified in <instruction>
  Avoid – Avoid the subject event as per the <instruction>
  Monitor – Attend to information sources as described in <instruction>
  Assess – Evaluate the information in this message.  (This value SHOULD NOT be used in public warning applications.)
  AllClear – The subject event no longer poses a threat or concern and any follow on action is described in <instruction>
  None – No action recommended
</pre>

<source lang="php">
  $alert->getResponseType();
</source>

===setResponseType($val)===

sets the value of the ResponseType

<pre>
The code denoting the type of action recommended for the target audience (OPTIONAL)
(2) Multiple instances MAY occur within an <info> block.
</pre>
This method will return false if not one of thes values is used:
<pre>
  Shelter – Take shelter in place or per <instruction>
  Evacuate – Relocate as instructed in the <instruction>
  Prepare – Make preparations per the <instruction>
  Execute – Execute a pre-planned activity identified in <instruction>
  Avoid – Avoid the subject event as per the <instruction>
  Monitor – Attend to information sources as described in <instruction>
  Assess – Evaluate the information in this message.  (This value SHOULD NOT be used in public warning applications.)
  AllClear – The subject event no longer poses a threat or concern and any follow on action is described in <instruction>
  None – No action recommended
</pre>

<source lang="php">
  $alert->ResponseType('POS_VALUE');
</source>

===getUrgency()===

returns the Urgency

<pre>
The code denoting the urgency of the subject event of the alert message (REQUIRED)
(1) The <urgency>, <severity>, and <certainty> elements collectively distinguish less emphatic from more emphatic messages.
</pre>
<pre>
  Immediate - Responsive action SHOULD be taken immediately
  Expected - Responsive action SHOULD be taken soon (within next hour)
  Future - Responsive action SHOULD be taken in the near future
  Past - Responsive action is no longer required
  Unknown - Urgency not known
</pre>

<source lang="php">
  $alert->getUrgency();
</source>

===setUrgency($val)===

sets the value of the Urgency

<pre>
The code denoting the urgency of the subject event of the alert message (REQUIRED)
(1) The <urgency>, <severity>, and <certainty> elements collectively distinguish less emphatic from more emphatic messages.
</pre>
This method will return false if not one of thes values is used:
<pre>
  Immediate - Responsive action SHOULD be taken immediately
  Expected - Responsive action SHOULD be taken soon (within next hour)
  Future - Responsive action SHOULD be taken in the near future
  Past - Responsive action is no longer required
  Unknown - Urgency not known
</pre>

<source lang="php">
  $alert->setUrgency('POS_VALUE');
</source>

===getSeverity()===

returns the Severity

<pre>
The code denoting the severity of the subject event of the alert message (REQUIRED)
(1) The <urgency>, <severity>, and <certainty> elements collectively distinguish less emphatic from more emphatic messages.
</pre>
<pre>
  Extreme - Extraordinary threat to life or property
  Severe - Significant threat to life or property
  Moderate - Possible threat to life or property
  Minor – Minimal to no known threat to life or property
  Unknown - Severity unknown
</pre>

<source lang="php">
  $alert->getSeverity();
</source>

===setSeverity($val)===

sets the value of the Severity

<pre>
The code denoting the severity of the subject event of the alert message (REQUIRED)
(1) The <urgency>, <severity>, and <certainty> elements collectively distinguish less emphatic from more emphatic messages.
</pre>
This method will return false if not one of thes values is used:
<pre>
  Immediate - Responsive action SHOULD be taken immediately
  Expected - Responsive action SHOULD be taken soon (within next hour)
  Future - Responsive action SHOULD be taken in the near future
  Past - Responsive action is no longer required
  Unknown - Urgency not known
</pre>

<source lang="php">
  $alert->setSeverity('POS_VALUE');
</source>

===getCertainty()===

returns the Certainty

<pre>
The code denoting the certainty of the subject event of the alert message (REQUIRED)
(1) The <urgency>, <severity>, and <certainty> elements collectively distinguish less emphatic from more emphatic messages.
</pre>
<pre>
  Extreme - Extraordinary threat to life or property
  Severe - Significant threat to life or property
  Moderate - Possible threat to life or property
  Minor – Minimal to no known threat to life or property
  Unknown - Severity unknown
</pre>

<source lang="php">
  $alert->getCertainty();
</source>

===setCertainty($val)===

sets the value of the Certainty

<pre>
The code denoting the certainty of the subject event of the alert message (REQUIRED)
(1) The <urgency>, <severity>, and <certainty> elements collectively distinguish less emphatic from more emphatic messages.
</pre>
This method will return false if not one of thes values is used:
<pre>
  Extreme - Extraordinary threat to life or property
  Severe - Significant threat to life or property
  Moderate - Possible threat to life or property
  Minor – Minimal to no known threat to life or property
  Unknown - Severity unknown
</pre>

<source lang="php">
  $alert->setCertainty('POS_VALUE');
</source>

===getAudience()===

returns the Audience

<pre>
The text describing the intended audience of the alert message (OPTIONAL)
</pre>

<source lang="php">
  $alert->getAudience();
</source>

===setAudience($val)===

sets the value of the Audience

<pre>
The text describing the intended audience of the alert message (OPTIONAL)
</pre>

<source lang="php">
  $alert->setAudience('AUDIENCE');
</source>

===getEventCode()===

returns the EventCode Array

<pre>
A system-specific code identifying the event type of the alert message (OPTIONAL)
</pre>
<pre>
(1) Any system-specific code for event typing, in the form:
<eventCode>
  <valueName>valueName</valueName>
  <value>value</value>
</eventCode>
where the content of “valueName” is a user-assigned string designating the domain of the code, and the content of “value” is a string (which may represent a number) denoting the value itself (e.g., valueName ="SAME" and value="CEM").
(2) Values of “valueName” that are acronyms SHOULD be represented in all capital letters without periods (e.g., SAME, FIPS, ZIP).
(3)  Multiple instances MAY occur within an <info> block.
</pre>

<source lang="php">
  $alert->getEventCode();
</source>

===setEventCode($valn, $val, $index = false)===

sets the value of the EventCode

<pre>
A system-specific code identifying the event type of the alert message (OPTIONAL)
</pre>
<pre>
(1) Any system-specific code for event typing, in the form:
<eventCode>
  <valueName>valueName</valueName>
  <value>value</value>
</eventCode>
where the content of “valueName” is a user-assigned string designating the domain of the code, and the content of “value” is a string (which may represent a number) denoting the value itself (e.g., valueName ="SAME" and value="CEM").
(2) Values of “valueName” that are acronyms SHOULD be represented in all capital letters without periods (e.g., SAME, FIPS, ZIP).
(3)  Multiple instances MAY occur within an <info> block.
</pre>

<source lang="php">
  $alert->setEventCode('EVENT_NAME', 'EVENT_VALUE', INDEX_NUM);
</source>

===getEffective()===

returns the Effective

<pre>
The effective time of the information of the alert message (OPTIONAL)
</pre>
<pre>
(1) The date and time SHALL be represented in the DateTime Data Type (See Implementation Notes) format (e.g., “2002-05-24T16:49:00-07:00” for 24 May 2002 at 16: 49 PDT).
(2) Alphabetic timezone designators such as “Z” MUST NOT be used.  The timezone for UTC MUST be represented as “-00:00”.
(3) If this item is not included, the effective time SHALL be assumed to be the same as in <sent>.
</pre>

<source lang="php">
  $alert->getEffective();
</source>

===setEffective($val)===

sets the value of the Effective


This method uses strtotime() to convert a given time string to the CAP DateTime

posible values:
  2002-05-24T16:49:00-07:00
  24 May 2002 at 16:49 PDT
  now + 1 day + 1 hour + 1 min + 1 sec

<pre>
The effective time of the information of the alert message (OPTIONAL)
</pre>
<pre>
(1) The date and time SHALL be represented in the DateTime Data Type (See Implementation Notes) format (e.g., “2002-05-24T16:49:00-07:00” for 24 May 2002 at 16: 49 PDT).
(2) Alphabetic timezone designators such as “Z” MUST NOT be used.  The timezone for UTC MUST be represented as “-00:00”.
(3) If this item is not included, the effective time SHALL be assumed to be the same as in <sent>.
</pre>

<source lang="php">
  $alert->setEffective('2002-05-24T16:49:00-07:00');
</source>


===getOnset()===

returns the Onset

<pre>
The expected time of the beginning of the subject event of the alert message (OPTIONAL)
</pre>
<pre>
(1) The date and time SHALL be represented in the DateTime Data Type (See Implementation Notes) format (e.g., “2002-05-24T16:49:00-07:00” for 24 May 2002 at 16: 49 PDT).
(2) Alphabetic timezone designators such as “Z” MUST NOT be used.  The timezone for UTC MUST be represented as “-00:00”.
</pre>

<source lang="php">
  $alert->getOnset();
</source>

===setOnset($val)===

sets the value of the Onset


This method uses strtotime() to convert a given time string to the CAP DateTime

posible values:
  2002-05-24T16:49:00-07:00
  24 May 2002 at 16:49 PDT
  now + 1 day + 1 hour + 1 min + 1 sec
  
<pre>
The expected time of the beginning of the subject event of the alert message (OPTIONAL)
</pre>
<pre>
(1) The date and time SHALL be represented in the DateTime Data Type (See Implementation Notes) format (e.g., “2002-05-24T16:49:00-07:00” for 24 May 2002 at 16: 49 PDT).
(2) Alphabetic timezone designators such as “Z” MUST NOT be used.  The timezone for UTC MUST be represented as “-00:00”.
</pre>

<source lang="php">
  $alert->setOnset('2002-05-24T16:49:00-07:00');
</source>

===getExpires()===

returns the Onset

<pre>
The expiry time of the information of the alert message (OPTIONAL)
</pre>
<pre>
(1) The date and time SHALL be represented in the DateTime Data Type (See Implementation Notes) format (e.g., “2002-05-24T16:49:00-07:00” for 24 May 2002 at 16:49 PDT).
(2) Alphabetic timezone designators such as “Z” MUST NOT be used.  The timezone for UTC MUST be represented as “-00:00”.
(3) If this item is not provided, each recipient is free to set its own policy as to when the message is no longer in effect.
</pre>

<source lang="php">
  $alert->getExpires();
</source>

===setExpires($val)===

sets the value of the Onset


This method uses strtotime() to convert a given time string to the CAP DateTime

posible values:
  2002-05-24T16:49:00-07:00
  24 May 2002 at 16:49 PDT
  now + 1 day + 1 hour + 1 min + 1 sec
  
<pre>
The expiry time of the information of the alert message (OPTIONAL)
</pre>
<pre>
(1) The date and time SHALL be represented in the DateTime Data Type (See Implementation Notes) format (e.g., “2002-05-24T16:49:00-07:00” for 24 May 2002 at 16:49 PDT).
(2) Alphabetic timezone designators such as “Z” MUST NOT be used.  The timezone for UTC MUST be represented as “-00:00”.
(3) If this item is not provided, each recipient is free to set its own policy as to when the message is no longer in effect.
</pre>

<source lang="php">
  $alert->setExpires('2002-05-24T16:49:00-07:00');
</source>

===getSenderName()===

returns the Sender Name

<pre>
The text naming the originator of the alert message (OPTIONAL)
</pre>
<pre>
The human-readable name of the agency or authority issuing this alert.
</pre>
<source lang="php">
  $alert->getSenderName();
</source>

===setSenderName($val)===

sets the value of the Sender Name

<pre>
The text naming the originator of the alert message (OPTIONAL)
</pre>
<pre>
The human-readable name of the agency or authority issuing this alert.
</pre>

<source lang="php">
  $alert->setSenderName('SENDERNAME');
</source>

===getHeadline()===

returns the Headline

<pre>
The text headline of the alert message (OPTIONAL)
</pre>
<pre>
A brief human-readable headline.  Note that some displays (for example, short messaging service devices) may only present this headline; 
it SHOULD be made as direct and actionable as possible while remaining short.  160 characters MAY be a useful target limit for headline length.
</pre>
<source lang="php">
  $alert->getHeadline();
</source>

===setHeadline($val)===

sets the value of the Headline

<pre>
The text headline of the alert message (OPTIONAL)
</pre>
<pre>
A brief human-readable headline.  Note that some displays (for example, short messaging service devices) may only present this headline; 
it SHOULD be made as direct and actionable as possible while remaining short.  160 characters MAY be a useful target limit for headline length.
</pre>

<source lang="php">
  $alert->setHeadline('HEADLINE');
</source>

===getDescription()===

returns the Description

<pre>
The text describing the subject event of the alert message (OPTIONAL)
</pre>
<pre>
An extended human readable description of the hazard or event that occasioned this message.
</pre>
<source lang="php">
  $alert->getDescription();
</source>

===setDescription($val)===

sets the value of the Description

<pre>
The text describing the subject event of the alert message (OPTIONAL)
</pre>
<pre>
An extended human readable description of the hazard or event that occasioned this message.
</pre>

<source lang="php">
  $alert->setDescription('DESCRIPTION');
</source>

===getInstruction()===

returns the Instruction

<pre>
The text describing the recommended action to be taken by recipients of the alert message (OPTIONAL)
</pre>
<pre>
An extended human readable instruction to targeted recipients.  
If different instructions are intended for different recipients, they should be represented by use of multiple <info> blocks.
</pre>
<source lang="php">
  $alert->getInstruction();
</source>

===setInstruction($val)===

sets the value of the Instruction

<pre>
The text describing the recommended action to be taken by recipients of the alert message (OPTIONAL)
</pre>
<pre>
An extended human readable instruction to targeted recipients.  
If different instructions are intended for different recipients, they should be represented by use of multiple <info> blocks.
</pre>

<source lang="php">
  $alert->setInstruction('INSTUCTION');
</source>

===getWeb()===

returns the Web

<pre>
The identifier of the hyperlink associating additional information with the alert message (OPTIONAL)
</pre>
<pre>
A full, absolute URI for an HTML page or other text resource with additional or reference information regarding this alert.
</pre>
<source lang="php">
  $alert->getWeb();
</source>

===setWeb($val)===

sets the value of the Web

<pre>
The identifier of the hyperlink associating additional information with the alert message (OPTIONAL)
</pre>
<pre>
A full, absolute URI for an HTML page or other text resource with additional or reference information regarding this alert.
</pre>

<source lang="php">
  $alert->setWeb('WEB');
</source>

===getContact()===

returns the Instruction

<pre>
The text describing the contact for follow-up and confirmation of the alert message (OPTIONAL)
</pre>
<source lang="php">
  $alert->getContact();
</source>

===setContact($val)===

sets the value of the Instruction

<pre>
The text describing the contact for follow-up and confirmation of the alert message (OPTIONAL)
</pre>
<pre>
A full, absolute URI for an HTML page or other text resource with additional or reference information regarding this alert.
</pre>

<source lang="php">
  $alert->setContact('CONTACT');
</source>


===getParameter()===

returns the Parameter Array

<pre>
A system-specific additional parameter associated with the alert message (OPTIONAL)
</pre>
<pre>
(1) Any system-specific datum, in the form:
<parameter>
  <valueName>valueName</valueName>
  <value>value</value>
</parameter>
 where the content of “valueName” is a user-assigned string designating the domain of the code, and the content of “value” is a string (which may represent a number) denoting the value itself (e.g., valueName ="SAME" and value="CIV").
(2) Values of “valueName” that are acronyms SHOULD be represented in all capital letters without periods (e.g., SAME, FIPS, ZIP).
(3) Multiple instances MAY occur within an <info> block.
</pre>

<source lang="php">
  $alert->getParameter();
</source>

===setParameter($valn, $val, $index = false)===

sets the value of the Parameter

<pre>
A system-specific additional parameter associated with the alert message (OPTIONAL)
</pre>
<pre>
(1) Any system-specific datum, in the form:
<parameter>
  <valueName>valueName</valueName>
  <value>value</value>
</parameter>
 where the content of “valueName” is a user-assigned string designating the domain of the code, and the content of “value” is a string (which may represent a number) denoting the value itself (e.g., valueName ="SAME" and value="CIV").
(2) Values of “valueName” that are acronyms SHOULD be represented in all capital letters without periods (e.g., SAME, FIPS, ZIP).
(3) Multiple instances MAY occur within an <info> block.
</pre>

<source lang="php">
  $alert->setParameter('PARAMETER_NAME', 'PARAMETER_VALUE', INDEX_NUM);
</source>

===getResource($index)===

returns the instanz of the resourceBlock on the given index (default: 0)

===setResource($index = false)===

create a new resourceBlock instanz at the given index

this will create a new resource block part of the cap
<source lang="php">
  $cap->setResource();
</source>

===addResource($index = false)===

redirect of [[CAP_Processor#setResource($index = false)|setResource()]]

<source lang="php">
  $cap->addResource();
</source>


===getArea($index)===

returns the instanz of the areaBlock on the given index (default: 0)

===setArea($index = false)===

create a new areaBlock instanz at the given index

this will create a new area block part of the cap
<source lang="php">
  $cap->setArea();
</source>

===addArea($index = false)===

redirect of [[CAP_Processor#setArea($index = false)|setArea()]]

<source lang="php">
  $cap->addArea();
</source>
