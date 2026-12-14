+++
author = "Deep Mehta"
title = "Library Management System"
date = "2019-08-01"
description = "An ASP.NET Core library management demo with a web frontend, REST API, and Azure integrations."
tags = [
    "c#",
    "azure",
    "asp.net",
    "demo"
]
+++

### Introduction

---

This ASP.NET Core project demonstrates how Azure services fit into a library management application. Librarians can manage the catalog, while students can browse, check out, and return books.

The hosted demo is no longer available. The original screenshots and source code are still available:

1. [REST API source](https://github.com/deep-mm/LibraryManagementSystem/tree/main/LMS.APILayer)
    ![LMS API](/images/projects/lms_api.png)
2. [MVC frontend source](https://github.com/deep-mm/LibraryManagementSystem/tree/main/LMS.MVC)
    ![LMS Website](/images/projects/lms_website.png)

### Azure Services

---

The original demo used Azure App Service for hosting, Azure Search for catalog search, Azure SQL Database and Cosmos DB for data, Azure Cache for Redis for caching, and Azure Storage for images. It also used Key Vault for secrets, Application Insights for telemetry, and Azure Active Directory for authentication.

![LMS Azure Services](/images/projects/lms_azure.png)

{{< notice info "Project Artifacts & Details" >}}
**Repository:** [Library Management System](https://github.com/deep-mm/LibraryManagementSystem)

**Technology:** Azure, ASP.NET, C#
{{< /notice >}}