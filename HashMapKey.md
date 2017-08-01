## Person
|Field|Key Name|Description|
|------|---|--------|
|Type|Graph.Person.TYPE|"person"|
|Name| Graph.Person.NAME |Person's name|
|Phone Number| Graph.Person.PHONE_NUMBER |Person's phone number|
|Work Phone Number| Graph.Person.WORK_PHONE_NUMBER |Person's work phone number|
|Home Phone Number| Graph.Person.HOME_PHONE_NUMBER |Person's home number|
|Email| Graph.Person.EMAIL_ADDRESS |Person's email address|
|Contact| Graph.Person.CONTACT_ID |Id in PersonalGraph Contact|
|Node id| Graph.Person.NODE_ID |Node id in ParseTree|


## Image
|Field|Key Name|Description|
|------|---|--------|
|Type| Graph.Image.TYPE |"image"|
 |Uri| Graph.Image.URI |Uri in Android System|
 |Taken time| Graph.Image.TAKEN_TIME |Time when picture was took|
 |Node id| Graph.Image.NODE_ID | Node id in ParseTree|


## Place
|Field|Key Name|Description|
|------|---|--------|
|Type| Graph.Place.Type |"place"|
|Name| Graph.Place.NAME |Place Name|
|GPS Coordinate| Graph.Place.GPS_COORDINATE |Place Coordinates|
|Stress Address| Graph.Place.STREET_ADDRESS |Street name and No.|
|PLACE_CATEGORY| Graph.Place.PLACE_CATEGORY |The visited places|
|Node id| Graph.Place.NODE_ID |Node id in ParseTree|


## Event
|Field|Key Name|Description|
|------|---|--------|
|Type| Graph.Event.Type |"event"|
|Name| Graph.Event.NAME |Event Name|
|Start time| Graph.Event.START_TIME |The start time of event|
|End time| Graph.Event.END_TIME |The end time of event|
|Event category| Graph.Event.EVENT_CATEGORY |Mars don't know what is this|
|Calendar|Graph.Event.CALENDAR_ID|Id in Calendar|
|Time| Graph.Event.TIME |Time|
|Node id| Graph.Event.NODE_ID |Node id in ParseTree|


## Browser Search
|Field|Key Name|Description|
|------|---|--------|
|Type| Graph.BrowserSearch.TYPE |"browser_search"|
|Title| Graph.BrowserSearch.TITLE |The website search keyword|
|Node id| Graph.BrowserSearch.NODE_ID |Node id in ParseTree|


## Browser Visit
|Field|Key Name|Description|
|------|---|--------|
|Type| Graph.BrowseVisit.TYPE |"browser_search"|
|Title| Graph.BrowseVisit.TITLE |Title of history website|
|Node id| Graph.BrowseVisit.URL |Node id in ParseTree|
|Node id| Graph.BrowserVisit.NODE_ID |Node id in ParseTree|


--------------------------------------------BROWSERVISIT----------------------------------------------------
	Graph.BrowseVisit.TYPE
	Graph.BrowseVisit.TITLE
	Graph.BrowseVisit.URL
	Graph.BrowseVisit.NODE_ID
--------------------------------------------FLIGHT-----------------------------------------------------------
	Graph.Flight.TYPE
	Graph.Flight.ARRIVAL_AIRPORT
	Graph.Flight.ARRIVAL_TIME
	Graph.Flight.DEPARTURE_AIRPORT
	Graph.Flight.DEPARTURE_TIME
	Graph.Flight.FLIGHT_NUMBER
	Graph.Flight.FLIGHT_SELLER
	Graph.Flight.NODE_ID
--------------------------------------------TICKET-----------------------------------------------------------
	Graph.Ticket.TYPE
	Graph.Ticket.NUMBER
	Graph.Ticket.SEAT
	Graph.Ticket.OWNER
	Graph.Ticket.DESCRIPTION
	Graph.Ticket.NODE_ID
--------------------------------------------ORDER-----------------------------------------------------------
	Graph.Order.TYPE
	Graph.Order.NUMBER
	Graph.Order.SELLER
	Graph.Order.NODE_ID
--------------------------------------------DOCUMENT-------------------------------------------------------
	Graph.Document.TYPE
	Graph.Document.ID
	Graph.Document.TITLE
	Graph.Document.CREATED_TIME
	Graph.Document.MODIFIED_TIME
	Graph.Document.DESCRIPTION_TIME
	Graph.Document.SIZE
	Graph.Document.NODE_ID
---------------------------------------------------------------------------------------------------
    	Graph.SYNTAX_TREE
	Graph.CARD_LIST              



CURRENT_MESSAGE_CONTACT_NAME
CURRENT_MESSAGE_RELATIVE_POSITION              
CURRENT_MESSAGE_EMBEDDED_TIME
CURRENT_MESSAGE_TEXT_BOX_ACCESSIBILITY_NODE_INFO


Session.TRIGGER_SOURCE

















