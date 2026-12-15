+++
author = "Deep Mehta"
title = "QnA - PlugnPlay"
date = "2022-01-05"
description = "A customizable FAQ bot built with the former Azure QnA Maker service."
tags = [
    "github",
    "azure",
    "bot",
    "cognitive",
    "IP",
    "AI",
    "DevOps"
]
+++

![Architecture overview for the PlugnPlay QnA bot](/images/projects/qna_main.png)

## Introduction

---

This project demonstrated how to deploy a customizable FAQ bot using Azure QnA Maker. QnA Maker has been retired, so the examples below document the original implementation rather than a current deployment guide. For a new project, see [Azure custom question answering](https://learn.microsoft.com/en-us/azure/ai-services/language-service/question-answering/overview).

## Project Details

---

This project has 3 parts:

1. Backend where the **QnA Knowledge Base** service is hosted for which we utilize Azure.
2. GitHub Repository FAQ files are utilized to update the QnA service knowledge base automatically.
3. Frontend where you can interact with the QnA service, which in our case in GitHub Issues Bot & Azure Bot Service

The **Architecture** is defined in the diagram below:

![Architecture](/images/projects/qna_architecture.png)

Following Azure Resources are being utilized:

1. Azure Language Service - Store Knowledge Base
2. Azure Search Service - Question and Answer search
3. Azure Bot Service - Frontend for QnA
4. Azure App Service Plan & App Service - Hosting the bot

![Azure Resources](/images/projects/qna_resources.png)

## QnA Backend

---

The Backend language service and knowledge base initialization is automated using ARM templates and powershell scripts. The [QnA-Infra-Deploy](https://github.com/deep-mm/QnA-Service-PlugnPlay/blob/main/.github/workflows/deploy-infra.yml) workflow is responsible for deploying this onto Azure.

The [deploy.json](https://github.com/deep-mm/QnA-Service-PlugnPlay/blob/main/ARM_Template/deploy.json) ARM Template deploys the language service and search service. As an output of this ARM template we get the subscription key to the language service which we store as GitHub secret to be used in other workflows.

The [createLanguageProject.ps1](https://github.com/deep-mm/QnA-Service-PlugnPlay/blob/main/.github/scripts/createLanguageProject.ps1) script initialized the knowledge base with predefined witty chit-chat pairs. The original sample download is no longer publicly accessible.

With this, now we have our default QnA service up and running.

Next step is to add customized Question and Answer pairs to this knowledge base. For this we have created a GitHub action [QnA-KB-Deploy](https://github.com/deep-mm/QnA-Service-PlugnPlay/blob/main/.github/workflows/deploy-qna.yml), which is responsible for picking up all the md files within the [FAQs folder](https://github.com/deep-mm/QnA-Service-PlugnPlay/tree/main/FAQs) and automatically deploying all the question answer pairs withing these files to the knowledge base.

These markdown files expect a certain format to be picked up by the automated script.

![FAQ file format](/images/projects/qna_faq_format.png)

The knowledge base can be explored and tested in the [Language Studio](https://language.cognitive.azure.com/).

![Language Studio](/images/projects/qna_lang_studio.png)

## QnA Frontend

---

The frontend here is of 2 different types:

1. [GitHub Issues Bot](https://github.com/deep-mm/QnA-Service-PlugnPlay/issues/1) (Doesn't require any additional infrastructure)
The [GH-Issue-Bot workflow](https://github.com/deep-mm/QnA-Service-PlugnPlay/blob/main/.github/workflows/gh-issue-bot.yml) listened for issue comments starting with `@bot`, called the QnA API, and posted the answer back to the issue. The [current question answering REST API](https://learn.microsoft.com/en-us/rest/api/language/question-answering/question-answering/get-answers) documents the replacement service.

    ![GitHub Issue Bot](/images/projects/qna_issue_bot.png)

2. Azure Bot Service (required infrastructure; original demo no longer available)
The Azure Bot service is an easy to deploy service and can be used across various channels including Web chat, Microsoft Teams, Twilio etc. In the backend it also does the same task of reaching out to the QnA service and getting back the answers.

    ![Azure Bot Service](/images/projects/qna_azure_bot.png)

## How to use

---

These are the original deployment steps, retained for reference. They are not instructions for deploying a new bot today.

1. Download the Release v1 code from here [Download](https://github.com/deep-mm/QnA-Service-PlugnPlay/archive/refs/tags/v1.zip)
2. Create a GitHub repository and upload the downloaded code there.
3. Ensure you have an active azure account and subscription, if not you can create one here: [Create Azure Account for Free](https://azure.microsoft.com/en-in/free/).
4. Add the following secrets in your GitHub repository

    ![GitHub Secrets](/images/projects/qna_secrets.png)

    a. AZURE_CREDENTIALS as explained here: [Azure Login GitHub Action](https://github.com/marketplace/actions/azure-login#configure-a-service-principal-with-a-secret)

    b. PAT - Create a GitHub PAT as explained here: [How to create a GitHub PAT](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) with scope as **repo**.

    c. QNANAME - This must be a unique name across azure, to verify you can enter it here: [Name verification](https://portal.azure.com/#create/Microsoft.CognitiveServicesTextAnalyticsWithConfigurations) and verify that it is being accepted.

5. Update the file under `.github > variables > qna.json`. Here update the subscriptionId value to your azure subscription id, and the qnaName value to the qnaName you finalized in **step 4c**.
6. Before you deploy the infrastructure, we need to agree to responsible AI terms on Azure. For doing this, we will just create a sample resource and then delete it. [Create a Language Service](https://ms.portal.azure.com/#create/Microsoft.CognitiveServicesTextAnalyticsWithConfigurations) with any name and then delete it.
7. Now run the workflow QnA-Infra-Deploy manually which will deploy the resources onto Azure.
8. Next, go to the folder `FAQs`, and here you can update the markdown files to any question answers you wish to see your bot reply.
9. Now the workflow QnA-KB-Deploy will be triggered and your updated QnA will be deployed to knowledge base.
10. You can go to the [Language Portal](https://language.cognitive.azure.com/) to verify the same.

That's it! We have out service up and running.
To test it out, you can create a new issue in the same repository, and add a comment `@Bot {your question}` and in about 15 seconds you should see the reply coming in!

To deploy the **Azure Bot service**

1. Go to [Language Portal](https://language.cognitive.azure.com/).
2. Open the project with the name you entered in the qnaName variable.
3. Go to `Deploy Knowledge Base`
4. Click on `Create a bot`
5. Now follow the steps and deploy it to the resource group QnA Maker.
6. **[IMPORTANT]** Once deployed, go to the app service plan that it created and click on Scale Up. Here change the pricing tier to F1 to avoid any charges to your account.

That's it! We have our bot up and running.
Simply go to the web app bot resource, and select Test in Web Chat. Now you will be able to test your question answers here.

{{< notice info "Project Artifacts & Details" >}}
**GitHub Issues Bot:** [GitHub Issue Bot](https://github.com/deep-mm/QnA-Service-PlugnPlay/issues/1)

**Repository** [https://github.com/deep-mm/QnA-Service-PlugnPlay](https://github.com/deep-mm/QnA-Service-PlugnPlay)

**Technology:** Azure, Cognitive, GitHub, DevOps
{{< /notice >}}
