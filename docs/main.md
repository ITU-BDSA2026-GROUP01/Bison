::: titlepage
![image](./images/itulogo.jpg){width="100%"}

**Analysis, Design and Software Architecture**

**BSANDSA1KU**

**Group01 Group Rapport**

Co-authored-by: Asbjørn Käszner Raun arau@itu.dk\
Co-authored-by: Beytullah Mirac Özdemir beyo@itu.dk\
Co-authored-by: Rasmus Johannes Anker Hansen rajh@itu.dk\
Co-authored-by: Ratish Shrestha rats@itu.dk\
Co-authored-by: Tim Stefan Corell Nielsen tico@itu.dk

2026-12-20
:::

+------------------------+------------------------------------------------------+-------------------+
| ::: minipage           | ::: minipage                                         | ::: minipage      |
| **Name**               | **ITU ID**                                           | **GitHub handle** |
| :::                    | :::                                                  | :::               |
+:=======================+:=====================================================+:==================+
| ::: minipage           | ::: minipage                                         | ::: minipage      |
| Asbjørn Käszner Raun   | ![image](./images/Asbjorn.jpg){width="\\linewidth"   | ottosteinman      |
| :::                    | height="0.9\\rowh"}                                  | :::               |
|                        | :::                                                  |                   |
+------------------------+------------------------------------------------------+-------------------+
| ::: minipage           | ::: minipage                                         | ::: minipage      |
| Beytullah Mirac        | ![image](./images/Beytullah.jpg){width="\\linewidth" | Beytullah-Ozdemir |
| Özdemir                | height="0.9\\rowh"}                                  | :::               |
| :::                    | :::                                                  |                   |
+------------------------+------------------------------------------------------+-------------------+
| ::: minipage           | ::: minipage                                         | ::: minipage      |
| Rasmus Johannes Anker  | ![image](./images/Rasmus.jpg){width="\\linewidth"    | Rasmus-Hansen     |
| Hansen                 | height="0.9\\rowh"}                                  | :::               |
| :::                    | :::                                                  |                   |
+------------------------+------------------------------------------------------+-------------------+
| ::: minipage           | ::: minipage                                         | ::: minipage      |
| Ratish Shrestha        | ![image](./images/Ratish.jpg){width="\\linewidth"    | Rats07            |
| :::                    | height="0.9\\rowh"}                                  | :::               |
|                        | :::                                                  |                   |
+------------------------+------------------------------------------------------+-------------------+
| ::: minipage           | ::: minipage                                         | ::: minipage      |
| Tim Stefan Corell      | ![image](./images/Tim.jpg){width="\\linewidth"       | timscn123         |
| Nielsen                | height="0.9\\rowh"}                                  | :::               |
| :::                    | :::                                                  |                   |
+------------------------+------------------------------------------------------+-------------------+

# Design & architecture

## Domain model

The domain model describes the concepts Bison is about: users share
observations of birds, and other users comment on them or propose a
different taxon. Figure [1](#fig:domain){reference-type="ref"
reference="fig:domain"} shows the model.

<figure id="fig:domain" data-latex-placement="!htb">
<img src="./images/domain-model.png" />
<figcaption>Domain model of Bison.</figcaption>
</figure>

`Post` is an abstract class holding the text, the timestamp and the
`Author`. `Observation`, `Comment` and `Proposal` inherit from it.

An `Observation` refers to the `Taxon` the author believes they saw. It
may also have a media path (picture, video or audio) with a license. It
owns zero or more `Comment`s and `Proposal`s. A `Proposal` refers to the
observation and to the `Taxon` the author suggests instead.

`Taxon` is a tree. Each taxon has an optional parent and a list of
children, for example an order, its families, genera and species. Its
method `IsSubTaxon` tells whether a taxon lies below another one. The
taxon filter uses this method.

User accounts come from ASP.NET Identity. `ApplicationUser` extends
`IdentityUser` and stores the credentials. It is not connected to
`Author` by a foreign key. The two are matched by email address. The
full name of a user is stored as an Identity claim called `FullName`.

## Architecture - In the small

Bison uses an onion architecture with three layers, each its own
project. A layer may only depend on layers inside it.
Figure [2](#fig:onion){reference-type="ref" reference="fig:onion"} shows
the layers and which classes live in each.

<figure id="fig:onion" data-latex-placement="!htb">
<img src="./images/onion-temp.png" />
<figcaption>The layers of Bison and the classes in each
layer.</figcaption>
</figure>

#### Core (inner layer).

`Bison.Core` holds the domain model from
Figure [1](#fig:domain){reference-type="ref" reference="fig:domain"}:
`Post`, `Observation`, `Comment`, `Proposal`, `Author` and `Taxon`. It
also holds the DTOs used to pass data to the views, and domain rules
such as the allowed picture licenses (`PictureLicenses`) and the media
type detection (`TypeOfMedia`). Core does not depend on any other layer.

#### Infrastructure (middle layer).

`Bison.Infrastructure` depends only on Core. It contains everything that
stores or processes data: the database context (`BisonDBContext`),
`ApplicationUser` for ASP.NET Identity, the migrations and the seed
data. It also contains the repository (`PostRepository`), which runs all
queries, and the services (`PostService`, `ObservationService`), which
validate input and convert entities to DTOs. The taxon filter
(`ObservationTaxonFilterService`) wraps code generated from a
Dafny-verified specification.

#### Web (outer layer).

`Bison.Web` depends on Infrastructure and Core. It contains the Razor
Pages and their page models, the Identity pages, the static files and
`Program.cs`, which wires everything together. `PictureStorage` is also
in this layer, because it needs the web root path of ASP.NET to save
uploaded files.

Page models only call services. Services call repositories, and
repositories call the database. Data flows back to the page as DTOs, so
the views never see the database entities directly.

## Architecture of deployed application

Bison is a client-server application.
Figure [3](#fig:deploy){reference-type="ref" reference="fig:deploy"}
shows the deployed system.

<figure id="fig:deploy" data-latex-placement="!htb">
<img src="./images/deployed-application.png" />
<figcaption>Deployment diagram of Bison.</figcaption>
</figure>

#### Client.

The client is the user's web browser. It sends HTTPS requests and
renders the HTML, CSS and media that the server returns. No Bison code
runs in the client apart from a little JavaScript for the filter.

#### Server.

The server is the ASP.NET Core application `Bison.Web`, running on
Kestrel in an Azure App Service called `bdsagroup01bison` in the Denmark
East region. It serves the Razor Pages and the static files. The SQLite
database (`Data/bison.db`) and the uploaded media (`wwwroot/uploads`)
are stored on the file system of the App Service.

#### Communication.

The browser and the server communicate over HTTPS. Pages are fetched
with GET requests, and forms, including file uploads, are sent with POST
requests. After login, an Identity cookie identifies the user. \[If
configured:\] Login with GitHub redirects the browser to GitHub and back
to `/signin-github`.

#### Deployment.

A GitHub Actions workflow builds and publishes the application on every
push to `main` and deploys it to the App Service (see
Section [2.1](#sec:build){reference-type="ref" reference="sec:build"}).

## User activities

*Illustrate typical scenarios of a user journey through your Bison
application. That is, start illustrating the first page that is
presented to a non-authorized user, illustrate what a non-authorized
user can do with your Bison application, and finally illustrate what a
user can do after authentication.\
Make sure that the illustrations are in line with the actual behavior of
your application.*

When a user opens the bison application, they are put on the home page
which displays the public timeline. This timeline includes all posts by
other registered users, sorted by the most recent uploaded at the top. A
user that is not registered/authorized can only view these public
timelines and individual users' timelines. To be able to upload
observation, proposal or comments, users must register by logging in.

![Activity diagram of an unauthorized user's journey through the
application](./images/Activity Diagram1.png){#fig:UserActivity
width="50%"}

A registered user can post observations and reply to observations from
other authorized users. They are also able to view their own private
profile, which includes their observations, comments and proposals they
have made.

## Sequence of functionality/calls through Bison

*With a UML sequence diagram, illustrate the flow of messages and data
through your Bison application. Start with an HTTP request that is send
by an unautho- rized user to the root endpoint of your application and
end with the completely rendered web-page that is returned to the user.\
Make sure that your illustration is complete. That is, likely for many
of you there will be different kinds of "calls" and responses. Some HTTP
calls and responses, some calls and responses in C# and likely some
more. (Note the previous sentence is vague on purpose. I want that you
create a complete illustration.)*

-yuck - UML seq diagram - like GoLang, http request from user sent -\>
server

## Own Feature

As a group, we chose to extend the picture upload from week 11 so that
users can also attach video and audio to their observations. We thought
this would make Bison better to use, since a photo is not always the
best way to show what a user has seen. When creating an observation, a
user can now upload a picture, a video or an audio file.
Figure [5](#fig:form){reference-type="ref" reference="fig:form"} shows
the upload form.

<figure id="fig:form" data-latex-placement="H">

<figcaption>The upload form with the size limits for each file type, the
storage counter and the license selection.</figcaption>
</figure>

`PictureStorage` validates that the file type is allowed and that the
file does not exceed the size limit (5 MB for pictures, 150 MB for
videos and 30 MB for audio). It saves the file under a random name in
`wwwroot/uploads` and returns its path. The upload folder is listed in
`.gitignore`. We reused the existing field for the picture path to store
the media path, so no database changes were needed.

When an observation is displayed, `TypeOfMedia` identifies the media
type from the file extension, and `_Media.cshtml` displays the
appropriate image, video or audio player.
Figure [6](#fig:media){reference-type="ref" reference="fig:media"} shows
an audio player and a video player on the public page. File handling is
kept in the Web layer, which follows the onion architecture.

<figure id="fig:media" data-latex-placement="H">

<figcaption>Public observations page with an audio player (top) and a
video player (bottom).</figcaption>
</figure>

The new feature touches much of the existing application, so most of the
work was making it fit in. Because the media view is shared, videos and
audio now appear on the public page, the timelines, the observation page
and About me without extra code, and the taxon filter keeps working as
before. We reused the license from week 12, so every uploaded file
carries a license that is shown with it. Forget me had to change the
most. Deleting an observation must now also remove its files from
`wwwroot/uploads`, so Forget me calls `PictureStorage.DeleteAsync` and
no personal media stays on the server. Security stayed intact, because
uploads still require a login and the file check rejects HTML and
program files. Finally, we raised the upload limit to 160 MB, since the
default was too small for our largest videos.

We wrote `MediaUploadTests` together with the feature, so every rule was
tested while it was built. The tests check which file types are
accepted, that files over the size limit are rejected, and that deletion
works. This gave us confidence in the feature before it met the rest of
the application.

The feature followed the same process as every other change (Sections
2.1 and 2.2). It grew on its own feature branch and reached `main`
through a pull request. On the pull request, our CI workflow
`dotnet.yml` ran the whole test suite, which showed that Forget me and
the observation pages still worked with the new code. When the pull
request was merged, our deployment workflow published the feature to
Azure automatically.

After the presentation we got feedback that users should be able to see
how much storage is left, so they know whether a large video will fit.
We answered it with a storage counter next to the upload field. It has a
quota of 1 GB, safely below the 2 GB on Azure. The improvement went
through the same cycle as the feature itself, from issue to pull request
and deployment.

# Process

## Build, test, release, and deployment {#sec:build}

The project is built, tested and deployed using GitHub Actions
workflows.

### Testing

The workflow runs on every push, and on pull requests to the main
branch. It sets up .NET 8 and Dafny, compiles the Dafny code to C#, runs
restore to resolve .NET dependencies via NuGet and builds, installs
Playwright's Chromium (needed in the automated tests), and runs the
tests in .NET.\
This workflow runs continuously whenever new changes are proposed (via
pull requests) or pushed to main and the branch where there's an open
pull request, to catch failing tests.

<figure id="fig:test workflow" data-latex-placement="H">
<img src="./images/test workflow.jpg" style="width:50.0%" />
<figcaption>Activity diagram of test workflow</figcaption>
</figure>

### Releases

runs on releases with tags like v0.0.0. It publishes for win-x64,
linux-x64 and osx-x64, zips them, and appends them to the GitHub
release.\

<figure id="fig:release workflow" data-latex-placement="H">
<img src="./images/Release.jpg" style="width:50.0%" />
<figcaption>Activity diagram of GitHub release workflow</figcaption>
</figure>

### Deployment

runs on pushes to main (or manually). A build job creates the
application and publishes it for Azure, then uploads the artifact. A
deploy job signs in to Azure and deploys with azure/webapps-deploy with
secret credentials created by Azure itself.

<figure id="fig:Azure workflow" data-latex-placement="H">
<img src="./images/Azure deployment.jpg" style="width:50.0%" />
<figcaption>Activity diagram of Azure deployment workflow</figcaption>
</figure>

### Issue and PR management

runs daily and closes inactive issues and PRs using `actions/stale@v9`
(marked stale after 7 days and closed 4 days later).

## Team work

In our group, every task starts as an issue, and the project board gives
us an overview of all of them. The board is a view of the issues. Each
issue is a card, and its column shows its status, which is Todo, In
Progress or Done. Figure [10](#fig:board){reference-type="ref"
reference="fig:board"} shows the board. All 58 cards are in Done, and
Todo and In Progress are empty. We have finished everything we needed
to, so no feature is missing and no functionality is incomplete.

<figure id="fig:board" data-latex-placement="H">
<img src="./images/board1_waifu2x_photo_noise2_scale.png" />
<figcaption>Our project board with 0 items in Todo, 0 in In Progress and
58 in Done.</figcaption>
</figure>

After the presentation we added more functionality at the request of
Debasmita, namely the storage counter that shows how much upload space
is left. This is the part of the application that is least mature,
because it came late and has had the least testing in use.

Looking back, there is functionality we could have built with more time.
An upvote system would let users vote between the proposals on an
observation, so that the community decides which taxon fits best. That
would make the proposal feature more useful, because today all proposals
look equal.

Figure [11](#fig:flow){reference-type="ref" reference="fig:flow"} shows
the flow of a task. Someone creates an issue and assigns it to
themselves. The issue starts in Todo and moves to In Progress when the
work begins. The developer works on a feature branch and opens a pull
request when the task is done. The workflow `dotnet.yml` builds and
tests the code, and a teammate must approve the pull request. When it is
merged into `main`, the issue moves to Done.

<figure id="fig:flow" data-latex-placement="H">
<span class="image placeholder"
data-original-image-src="images/issue-flow.png"
data-original-image-title="" width="\textwidth"></span>
<figcaption>The flow from a new issue to a merge into main.</figcaption>
</figure>

## How to make *Bison* work locally

*There has to be some documentation on how to come from cloning your
project to a running system. That is, all examiners have to know
precisely what to do in which order. Likely, it is best to describe how
we clone your project, which commands we have to execute, and what we
are supposed to see then.*

### Prerequisites {#local req}

The .NET project needs certain runtime to work:

- ASP.NET Core Runtime 8.0

- .NET SDK 8.0

- .NET Runtime 8.0

### Cloning the project {#cloning}

To run the application, you first need to clone the repository with
Git:\
`git clone https://github.com/ITU-BDSA2026-GROUP01/Bison`

### The application

After cloning the repository, change directory into
`Bison/src/Bison.Web/` and run: `dotnet run`\
This will build and run the webserver on the computer. The default
configuration of the app is to use `https://localhost:7102`.

Once the webserver has started, it will show the port used in the
localhost URL. Finally open that URL in a browser and a page with the
title \"Bouffalant!\" should show.

## How to run test suite locally

### Running the tests

Firstly, ensure that the requirements of the previous sections
[2.3.1](#local req){reference-type="ref" reference="local req"} and
[2.3.2](#cloning){reference-type="ref" reference="cloning"} has been
met.\
Then at the root of the cloned repository `Bison/` run: `dotnet test`.\
Dotnet automatically runs all tests Bison package specified in Bison.sln
file as well as downloads any needed dependencies.

### Contents

The test suite is split into four test projects, one per layer, and they
are all written with xUnit:\
`BisonTest` tests the data layer. It runs the queries in
`PostRepository` against a temporary SQLite database, and checks the
ordering, the pagination, the mapping of the fields and the lookup by
author email.\
`CsvTest` tests the service layer. It runs `PostService` and
`ObservationService` against the same kind of isolated database, and
checks the validation of the input and the conversion of the entities to
DTOs.\
`WebserverTest` tests the Web layer. It covers the page models and the
endpoints of the timeline, the observation, the comment and proposal and
the About me pages. It also covers the rules for the media upload: which
file types are allowed, the size limits and the deletion. The taxon
filter service is tested here as well.\
`BisonE2ETest` contains the end-to-end tests, written with Playwright.
They drive a real browser against a running application, and check the
flow of sharing an observation and the security: HTML injected in a post
is rendered as text, and it is never executed.\
Each test creates its own temporary database or its own temporary upload
folder, and removes it when it is finished. Only the end-to-end tests
need a running server.

# Ethics & reflections

## License

The project and code is licensed under the MIT license. We chose this
license, so that other people can use our code with credits given.

## Use of AI

*State which LLM(s) were used during development of your project. In
case you were not using any, just state so. In case you were using an
LLM to support your development, briefly describe when and how it was
applied. In particular, describe how you validated the generated code.
Reflect in writing to which degree the responses of the LLM were
helpful. Discuss briefly if application of LLMs sped up your development
or if the contrary was the case.*

-CoPilot, Claude, TimsHomeCookedAIHermes, ChatGPT(?), VsCode Ai

-specifically the scaffolding and logon system updates where book was in
derelict .net version older than 8.

-in great deal used to check if code worked and to debug error
messages.\
Use of AI? yes.. how much? yes.. which one? yes..
