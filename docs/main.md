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

---
title: _Bison_ Project Report
subtitle: ITU BDSA 2026 Group ``
author:
- "Eduard Kamburjan github:Edkamb"
- ...
numbersections: true
---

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
<img src="./images/Onion.jpg" />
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

Page models call the services, and the ones that handle uploads also
call `PictureStorage`. Services call repositories, and repositories call
the database. `PictureStorage` saves the files on disk and only the file
path is stored in the database. Observations, comments and proposals
flow back to the page as DTOs, so the views never see these database
entities directly.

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

### Unauthorized user

When a user is not logged in, opening the Bison application displays the
public timeline, which shows all observations from registered users,
sorted by the most recently uploaded observations at the top. An
anonymous user can view the public timeline, an individual user's
timeline and individual observations. However, they cannot create
observations, comments or proposals. To perform these actions, the user
must register or log in which requires entering their details and
confirming their email.

<figure id="fig:UserActivity" data-latex-placement="!htb">
<img src="./images/Activity Diagram1.png" style="width:50.0%" />
<figcaption>Activity diagram of an unauthorized user’s journey through
the application</figcaption>
</figure>

### Authorized user

<figure id="fig:AuthorizedUserActivity" data-latex-placement="H">
<img src="./images/AuthorizedActivityDiagram2.png"
style="width:75.0%" />
<figcaption>Activity diagram of an authorized user’s journey through the
application</figcaption>
</figure>

When a logged in user opens the Bison application, similarly, they are
taken to the public timeline where they can view all observations. From
here, they can view their own timeline, create an observation, open an
individual observation and add a comment and/or proposal. They can also
open the \"About me\" page to view their account information and use the
\"Forget me\" feature to delete their account. When deleting their
account, they can choose whether they want to keep their observations
online. Finally, the user can also log out and return to the anonymous
public timeline view.

## Sequence of functionality/calls through Bison

<figure id="fig:LoggedInUserActivity" data-latex-placement="H">
<img src="./images/Bison request.jpg" style="width:100.0%" />
<figcaption>UML sequence diagram of an unauthorized user’s request to
the root endpoint (GET /), from the HTTP request to the completely
rendered page.</figcaption>
</figure>

Figure [6](#fig:LoggedInUserActivity){reference-type="ref"
reference="fig:LoggedInUserActivity"} shows a UML sequence diagram of a
scenario, where an unauthorized user requests the root endpoint (GET /)
of Bison, from the HTTP request to the completely rendered page. There
are 3 different types of calls involved in this diagram: Firstly,
there's an HTTP request and responses between the browser and the
server, then there's C# method calls between the objects in our layers,
and SQL queries that EF-Core send the SQLite database. On top of that
the dashed arrows are indicators of returns and responses, and the
process is ordered in numbers.\

At the start of the diagram, the browser, sends GET / without any login
cookies (1). That request then passes through ASP.NET Core's middleware
pipeline (2): no static file matches the path, which results in routing
sending the request to the public page, authentication treating the user
as anonymous, and authorization allowing access, since the page has no
\[Authorize\] attribute. From there, ASP.NET Core calls OnGet on
PublicModel(3).

When all of that is complete, PublicModel then asks the service layer
for the taxa and the first page of observations (4). PostService and
PostRepository then run the two SQL queries against bison.db in the
Infrastructure layer (5), resulting in it returning the rows (6). The
repository then maps them to Taxon entities and ObservationDTOs from
Core and returns them to PublicModel (7). PublicModel now returns the
page (8), and ASP.NET Core asks the Razor views to render Public.cshtml
with \_Layout (9). Because the user is anonymous, the upload form is
left out, the observations are listed, and Login and Register links are
shown (10).\

Lastly, the finished HTML is returned to ASP.NET Core (11) and sent to
the browser as a 200 OK response (12). The browser then requests the
files that the page links to, which is stuff like: stylesheets, images
and uploaded media (13). These are directly served by ASP.NET Core as
static files, without running any page code, and with all of that
completed, the page is now completely rendered for the user (14).

## Own Feature

As a group, we chose to extend the picture upload from week 11 so that
users can also attach video and audio to their observations. We thought
this would make Bison better to use, since a photo is not always the
best way to show what a user has seen. When creating an observation, a
user can now upload a picture, a video or an audio file.
Figure [7](#fig:form){reference-type="ref" reference="fig:form"} shows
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
Figure [8](#fig:media){reference-type="ref" reference="fig:media"} shows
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

## Team work {#sec:teamwork}

In our group, we organize our work with issues and a project board.
Every task is written as an issue, and the board is a view of these
issues, where each issue is a card and its column shows the status Todo,
In Progress or Done. Figure [12](#fig:board){reference-type="ref"
reference="fig:board"} shows the board right before hand-in. All 58
cards are in Done, and Todo and In Progress are empty, so no task on the
board is unresolved.

<figure id="fig:board" data-latex-placement="H">
<img src="./images/board1_waifu2x_photo_noise2_scale.png" />
<figcaption>Our project board with 0 items in Todo, 0 in In Progress and
58 in Done.</figcaption>
</figure>

One thing is still incomplete. Pressing Share several times quickly can
create duplicate posts, because the button stays active until the server
answers. With more time we would have disabled the button after the
first click. We also thought of adding other features, such as letting
users mark observations as favorites.

Figure [13](#fig:flow){reference-type="ref" reference="fig:flow"} shows
how a task goes from an issue to the main branch. Someone creates an
issue from our user story template and assigns it to themselves, and the
card is in Todo. When the work starts, the card moves to In Progress and
a feature branch is created. When the task is done, the developer opens
a pull request. The workflow `dotnet.yml` builds the code and runs all
tests, and a teammate must approve the pull request. If the checks fail
or the review is not approved, the developer continues on the branch.
When the pull request is merged into `main`, the card moves to Done.

We did not follow trunk-based development strictly. We split the tasks
of each week between us, and a subtask was only merged when it was done,
so that `main` always builds. Therefore our branches lived for a few
days and not a few hours, and we deleted old branches regularly.

<figure id="fig:flow" data-latex-placement="H">
<img src="./images/issue-flow1.png" style="height:85.0%" />
<figcaption>The flow from a new issue to a merge into main.</figcaption>
</figure>

## How to make *Bison* work locally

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
[2.3.2](#cloning){reference-type="ref" reference="cloning"} have been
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

The project and codes are licensed under the MIT license. We chose this
license, so that other people can use our code with credits given.

## Use of AI

We used GitHub Copilot (including the AI in VS Code), Claude and
ChatGPT, and one of us also ran a personal AI agent locally. The tools
supported our own problem solving and did not replace it. We used them
to understand error messages, to explain code and language features we
did not know, and to suggest ways to solve a problem. In our README we
set a rule for ourselves. When code is generated by an AI, the model is
listed as co-author in the commit, we must understand the code fully,
and we must test that the generated code works.

In practice, the AI worked like an extra teaching assistant when we were
stuck. We pasted error messages into it to learn what they meant, and we
used it for scaffolding and for updating the login system. The largest
use was in week 11, when we refactored the project to fit the onion
architecture. An AI helped us split the code into the projects Core,
Infrastructure and Web and update the namespaces and tests. We also used
it for parts of the Dafny filter and the About me page, and the locally
run agent rewrote our tests when we moved from a web service to Razor
Pages. GitHub's own Copilot feature suggested the title of our README.

We validated the generated code in four ways. We ran the application
locally and tried the feature by hand. Our automatic tests (unit tests,
UI tests and end-to-end tests) ran on every push through the workflow
`dotnet.yml`. A teammate had to approve every pull request, and we had
to be able to explain the code in it. When the code was wrong, we
corrected it ourselves.

Overall, the AI was helpful. It was especially good at pointing us in
the right direction, explaining errors and showing a different way to
solve a problem, and the code it generated needed our review before we
could use it. It sped up our development whenever we were stuck, because
we got feedback at once. It cost us time when it gave us code that we
did not understand, since we then had to fix or rewrite it.
