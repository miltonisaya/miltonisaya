# Milton Isaya

Software engineer in Tanzania. I build health information systems and the product software around them.

## Selected work

**[Land Surface Temperature](https://github.com/miltonisaya/landSurfaceTemperature)**
A Python plugin for QGIS that derives land surface temperature from Landsat and ASTER thermal imagery. It adds sixteen algorithms to the QGIS Processing toolbox.

**[DHIS2 coordinator reports](https://github.com/miltonisaya/dhis2-app-reports)**
A DHIS2 application for Health Education and Promotion reports used by UCS coordinators, built with the DHIS2 app runtime.

**[IMES public portal](https://github.com/miltonisaya/imes-public-portal)**
A DHIS2 dashboard, in React and Redux, that renders the views configured for the signed-in user.

**[SafariQuest API](https://github.com/miltonisaya/safari-quest-api)**
A Go API for SafariQuest, on Gin and GORM, with PostgreSQL, JWT authentication, role-based access, Goose migrations, Swagger, and WebSockets.

**[Mama na Mwana client](https://github.com/miltonisaya/mama-na-mwana-client)**
An Angular administration panel for the Mama na Mwana and RapidPro workflow, using Angular Material and Highcharts.

**[OpenSRP OVC](https://github.com/AbtPS3/opensrp-client-chw-ovc)**
An Android library, in Java, for the orphans and vulnerable children workflow, with AbtPS3.

**[OpenSRP HTS](https://github.com/Digital-Square-Tanzania/opensrp-client-chw-hts)**
An Android library, in Java, for HIV testing services, with Digital Square Tanzania. It links HTS to the other community modules. Related modules with my commits are TB and leprosy, GE, health facility, GBV, HPS, NCD, and [RDT capture](https://github.com/Digital-Square-Tanzania/rdt-capture).

## Organisation work

At UTALII, the main system is the [MNRT portal](https://gitlab.com/zechtz/MnrtPortal): Laravel and Angular, with PostgreSQL, Redis, and JWT. The Wildlife and Forest Crimes Information System is a Spring Boot API on PostgreSQL, with Flyway, Hibernate Spatial, OAuth2, and JasperReports, and a React client on Material UI. A second Laravel API there uses JWT, Sanctum, and spatial queries.

At the Ministry of Finance and Planning, [GIAMIS](https://gitlab.com/giamistz/giamis-backend) (Government Internal Audit Management Information System) is a JHipster service on Spring Boot, with PostgreSQL, Liquibase, JWT, Ehcache, and Hibernate Envers. The [frontend](https://gitlab.com/giamistz/frontend) is Angular and Angular Material.

[PlanRep](https://gitlab.com/tanzania-ps3/planrep) is the planning, budgeting, and reporting system for local government authorities. It exchanges data with DHIS2, FFARS, IFMIS, and the Muungano gateway.

At AbtPS3, the TFRA FIS application is a Spring Boot API and a React client on Material UI, in addition to the OpenSRP Android modules above.

At JAM Solutions, [Zan-MUTM](https://github.com/JAM-Solutions/zan-mutm-api) is the Zanzibar revenue collection system for local government authorities. The API is Spring Boot, with Spring Data JPA, Spring Security, Flyway, and Swagger. The [client](https://github.com/JAM-Solutions/zan-mutm-client) is React, Redux, and Material UI. The [point-of-sale client](https://github.com/JAM-Solutions/zan-mutm-pos-client) is Flutter. At Watabelabs, the safari booking API is Spring Boot.

At Digital Square Tanzania, the HPS programme also has DHIS2 HTML reports.

## Technologies

Service code is mostly Go, Java, and PHP.

Go services use Gin and GORM, with PostgreSQL, JWT, Goose migrations, Swagger, and WebSockets, as in [safari-quest-api](https://github.com/miltonisaya/safari-quest-api). [rest-api-go-gin](https://github.com/miltonisaya/rest-api-go-gin) uses Gin and SQL migrations.

Java services use Spring Boot, Spring Data JPA, Spring Security, Flyway, and OpenAPI. Reporting uses JasperReports. [tembea-api](https://github.com/miltonisaya/tembea-api) is a Spring Boot service on PostgreSQL. [spring-boot-chatbot](https://github.com/miltonisaya/spring-boot-chatbot) uses Spring Boot with LangChain4j and Ollama. DHIS2, RapidPro, and OpenSRP integrations are on this Java stack. Organisation services add JHipster and Liquibase on GIAMIS, and Hibernate Spatial with OAuth2 on the wildlife and forest crimes API. TFRA FIS, Zan-MUTM, and the safari booking API use the same Spring Boot shape.

Android work is Java on the OpenSRP client libraries linked above. The HTS library uses SQLCipher.

PHP work is Laravel. The UTALII portal is Laravel and Angular, with PostgreSQL, Redis, JWT, and Swagger. The other UTALII API adds Sanctum and spatial queries.

Administration interfaces are TypeScript. Panels use Angular and Angular Material, as in [mama-na-mwana-client](https://github.com/miltonisaya/mama-na-mwana-client) and the GIAMIS client. [angular-openlayers](https://github.com/miltonisaya/angular-openlayers) is Angular with OpenLayers. The UTALII portal client is Angular with Tailwind CSS. Dashboard interfaces use React, Vite, and Tailwind CSS, in [ui-ux-react-tailwind-admin-panel](https://github.com/miltonisaya/ui-ux-react-tailwind-admin-panel) and [vite-react-tailwind-admin-panel](https://github.com/miltonisaya/vite-react-tailwind-admin-panel). TFRA FIS, the wildlife and forest crimes client, and Zan-MUTM use React, Redux, and Material UI. Content sites use Next.js and Payload CMS.

DHIS2 applications are JavaScript, on the DHIS2 app runtime, React, and Redux, in [dhis2-app-reports](https://github.com/miltonisaya/dhis2-app-reports) and [imes-public-portal](https://github.com/miltonisaya/imes-public-portal). [shopit-api](https://github.com/miltonisaya/shopit-api) is Express with MongoDB.

Elixir uses Phoenix, LiveView, and Ecto on PostgreSQL, in [phoenix-blog](https://github.com/miltonisaya/phoenix-blog) and [phoenix-forum](https://github.com/miltonisaya/phoenix-forum).

The health platforms are DHIS2, RapidPro, OpenSRP, and OpenHIM. PostgreSQL is the database for the services that store data. Geospatial analysis is Python in QGIS, in [landSurfaceTemperature](https://github.com/miltonisaya/landSurfaceTemperature). Services that store geometry use Hibernate Spatial or Laravel spatial types.
