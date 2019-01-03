At this stage of development, four Personas have been defined for Rocky Mountain Names:

* [End User](#end-user)
* [Specialist End User](#specialist-end-user)
* [Site Data Contributor](#site-data-contributor)
* [System Administrator](#system-administrator)

<a name="end-user"></a>
# End User

The End User is envisioned to be any visitor to the Rocky Mountain Names pages who is not a specialist in a cultural heritage information management field. They may be a genealogist interested in family history; a journalist looking for story ideas about a person or organization of interest in the Colorado/Wyoming region; or a member of a local community interested in the history of their city or town. They may arrive at the Rocky Mountain Names pages via search engines or organically in the course of other research.

## End User tasks

* Viewing information about a named entity represented on the site
* Discovering links to additional information or materials about the named entities, hosted in outside repositories
* Viewing relationships between a named entity and other named entities on the site, or to geographic locations and/or time periods to which they are relevant
* Contributing information about a named entity to the Rocky Mountain Names project (for curator or administrative review)

## Use cases supporting the End User tasks

([under development](Use-Cases))

* View Named Entity
* Search Named Entities

<a name="specialist-end-user"></a>
# Specialist End User

The Specialist End User is envisioned to be any visitor to the Rocky Mountain Names pages who is a specialist in a cultural heritage information management field. They may be a cataloger or processing archivist looking to establish a form of name for purposes of resource description; a reference librarian responding to a patron request for information; or an authority control specialist seeking URIs for a named entity not represented in larger authority projects such as the [Library of Congress Name Authority File](https://id.loc.gov/authorities/names).

## Specialist End User tasks

* Viewing information about a named entity represented on the site
* Discovering links to additional information or materials about the named entities, hosted in outside repositories
* Viewing relationships between a named entity and other named entities on the site, or to geographic locations and/or time periods to which they are relevant
* Contributing information about a named entity to the Rocky Mountain Names project (for curator or administrative review)
* Incorporating named entity URIs and the data associated with them into their local collection management system(s), manually or through an API

## Use cases supporting the Specialist End User tasks

([under development](Use-Cases))

* View Named Entity
* Search Named Entities
* Download Named Entity
* Contribute Named Entity Data (For Review)

<a name="site-data-contributor"></a>
# Site Data Contributor

The Site Data Contributor is envisioned to be an authority control specialist, or an individual otherwise responsible for the management of metadata describing bibliographic and/or archival resources at their institution, who wishes to incorporate Rocky Mountain Names data into their collection management system(s) and to make contributions to Rocky Mountain Name(s) themselves from their own local name authority data stores. These data stores may be relational databases; plain text documents; spreadsheets or delimited text files; or data exported from a collection management system such as [ArchivesSpace](https://archivesspace.org) or an integrated library management system. The Site Data Contributor may act in a curatorial role for the Rocky Mountain Names project, though their responsibility for the site is not to the extent of that held by the [System Administrator](#system-administrator).

## Site Data Contributor tasks

* Contribute named entity information directly to the Rocky Mountain Names project
* Incorporate Rocky Mountain Names data in local collection management systems
* Review data contributions from Specialist End Users and other Site Data Contributors

## Use cases supporting the Site Data Contributor tasks

([under development](Use-Cases))

* View Named Entity
* Search Named Entities
* Download Named Entity
* Download Named Entities
* Contribute Named Entity Data (For Review)
* Contribute Named Entity Data
* Review Named Entity Data Contributions

<a name="system-administrator"></a>
# System Administrator

The System Administrator manages the Rocky Mountain Names project and the applications that support it. They perform data imports and exports, and remediate any data anomalies that exist in the data store. They publish data exports in various formats, including data dumps used by Site Data Contributors at their local institutions. They perform platform and application updates as needed. They make contributions from the Rocky Mountain Names project to national and international authority projects as appropriate.

## System Administrator tasks

* Manage named entity data in RDF
* Manage named entity data in an underlying database application
* Contribute named entity data to national and international authority projects as appropriate
* Perform necessary application and system upgrades
* Manage Rocky Mountain Names APIs

## Use cases supporting the System Administrator tasks

([under development](Use-Cases))
