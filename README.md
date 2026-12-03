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

**[OpenSRP TB and leprosy](https://github.com/Digital-Square-Tanzania/opensrp-client-chw-tb-leprosy)**
A Java library for community health worker TB and leprosy workflows, developed with Digital Square Tanzania.

## Technologies

Service code is mostly Go and Java.

Go services use Gin and GORM, with PostgreSQL, JWT, Goose migrations, Swagger, and WebSockets, as in [safari-quest-api](https://github.com/miltonisaya/safari-quest-api). [rest-api-go-gin](https://github.com/miltonisaya/rest-api-go-gin) uses Gin and SQL migrations.

Java services use Spring Boot, Spring Data JPA, Spring Security, Flyway, and OpenAPI. Reporting work uses JasperReports. [tembea-api](https://github.com/miltonisaya/tembea-api) is a Spring Boot service on PostgreSQL. [spring-boot-chatbot](https://github.com/miltonisaya/spring-boot-chatbot) uses Spring Boot with LangChain4j and Ollama. DHIS2, RapidPro, and OpenSRP integrations are on this Java stack.

Administration interfaces are TypeScript. Panels use Angular and Angular Material, as in [mama-na-mwana-client](https://github.com/miltonisaya/mama-na-mwana-client). [angular-openlayers](https://github.com/miltonisaya/angular-openlayers) is Angular with OpenLayers. Dashboard interfaces use React, Vite, and Tailwind CSS, in [ui-ux-react-tailwind-admin-panel](https://github.com/miltonisaya/ui-ux-react-tailwind-admin-panel) and [vite-react-tailwind-admin-panel](https://github.com/miltonisaya/vite-react-tailwind-admin-panel). Content sites use Next.js and Payload CMS.

DHIS2 applications are JavaScript, on the DHIS2 app runtime, React, and Redux, in [dhis2-app-reports](https://github.com/miltonisaya/dhis2-app-reports) and [imes-public-portal](https://github.com/miltonisaya/imes-public-portal). [shopit-api](https://github.com/miltonisaya/shopit-api) is Express with MongoDB.

Other backends are Elixir and PHP. Elixir uses Phoenix, LiveView, and Ecto on PostgreSQL, in [phoenix-blog](https://github.com/miltonisaya/phoenix-blog) and [phoenix-forum](https://github.com/miltonisaya/phoenix-forum). PHP uses Laravel.

The health platforms are DHIS2, RapidPro, OpenSRP, and OpenHIM. PostgreSQL is the database for the services that store data. Geospatial analysis is Python in QGIS, in [landSurfaceTemperature](https://github.com/miltonisaya/landSurfaceTemperature).
