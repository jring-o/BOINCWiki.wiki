
## BOINC concepts and features[](https://boinc.berkeley.edu/trac/wiki/ProjectMain#BOINCconceptsandfeatures "Link to this section")

-   Computing model
    -   [[Basic concepts]]
    -   [[Platforms]]
    -   [[Applications and Versions]]
    -   [[Jobs]]
    -   [[Jobs and data]]
    -   [[Redundancy and errors]]
    -   [[Work distribution]]
    -   [[Locality scheduling]]
    -   [[Trickle messages]]
-   Data management
    -   [[Files and file references]]
    -   [[File compression]]
    -   [[Explicit client file management]]

## Developing BOINC applications[](https://boinc.berkeley.edu/trac/wiki/ProjectMain#DevelopingBOINCapplications "Link to this section")

-   [Overview](https://boinc.berkeley.edu/trac/wiki/AppIntro)
    -   [The BOINC wrapper](https://boinc.berkeley.edu/trac/wiki/WrapperApp)
    -   [Apps that run in VirtualBox virtual machines](https://boinc.berkeley.edu/trac/wiki/VboxApps)
    -   [Apps that run in Docker containers](https://boinc.berkeley.edu/trac/wiki/BoincDocker)
    -   [Example applications](https://boinc.berkeley.edu/trac/wiki/ExampleApps)
-   Basic APIs
    -   [API for native apps](https://boinc.berkeley.edu/trac/wiki/BasicApi)
    -   [Cross-platform utility functions](https://boinc.berkeley.edu/trac/wiki/AppDev)
-   Special types of applications
    -   [Multicore applications](https://boinc.berkeley.edu/trac/wiki/AppMultiThread)
        -   [OpenCL CPU applications](https://boinc.berkeley.edu/trac/wiki/OpenclCpu)
    -   [Applications that use GPUs](https://boinc.berkeley.edu/trac/wiki/AppCoprocessor)
        -   [CUDA applications](https://boinc.berkeley.edu/trac/wiki/CudaApps)
        -   [OpenCL applications](https://boinc.berkeley.edu/trac/wiki/OpenclApps)
    -   [Non-CPU-intensive applications](https://boinc.berkeley.edu/trac/wiki/NonCpuIntensive)
    -   [MPI applications](https://boinc.berkeley.edu/trac/wiki/MpiApps)
-   Specialized APIs
    -   [Startup and status data](https://boinc.berkeley.edu/trac/wiki/StatusApi)
    -   [Diagnostics](https://boinc.berkeley.edu/trac/wiki/DiagnosticsApi)
    -   [Trickle messages](https://boinc.berkeley.edu/trac/wiki/TrickleApi)
    -   [Intermediate upload](https://boinc.berkeley.edu/trac/wiki/IntermediateUpload)
    -   [Apps that do network communication](https://boinc.berkeley.edu/trac/wiki/NetworkApps)
    -   [API for wrappers](https://boinc.berkeley.edu/trac/wiki/OptionsApi)
-   Adding graphics
    -   [Adding graphics to the manager's simple view](https://boinc.berkeley.edu/trac/wiki/ProjectSkin)
    -   [Graphics apps](https://boinc.berkeley.edu/trac/wiki/GraphicsApps)
    -   [Using OpenGL](https://boinc.berkeley.edu/trac/wiki/GraphicsApi)
    -   [Using HTML](https://boinc.berkeley.edu/trac/wiki/GraphicsHtml)
-   Customized scheduling
    -   [Plan classes](https://boinc.berkeley.edu/trac/wiki/AppPlan)
        -   [Specifying plan classes in XML](https://boinc.berkeley.edu/trac/wiki/AppPlanSpec)
        -   [Specifying plan classes in C++](https://boinc.berkeley.edu/trac/wiki/PlanClassFunc)
    -   [Job-level scheduler customization](https://boinc.berkeley.edu/trac/wiki/JobSched)
-   Languages other than C/C++
    -   [FORTRAN](https://boinc.berkeley.edu/trac/wiki/FortranApps)
    -   [Java](https://boinc.berkeley.edu/trac/wiki/JavaApps)
    -   [Python](https://boinc.berkeley.edu/trac/wiki/PythonApps)
    -   [PyMW: Python master/worker system](https://boinc.berkeley.edu/trac/wiki/PyMw)
-   [Dynamic library naming issues](https://boinc.berkeley.edu/trac/wiki/AppLibraries)
-   [Building applications](https://boinc.berkeley.edu/trac/wiki/CompileApp)
    -   [Windows](https://boinc.berkeley.edu/trac/wiki/CompileAppWin)
    -   [Mac OS X](https://boinc.berkeley.edu/trac/wiki/BuildMacApp)
    -   [Linux](https://boinc.berkeley.edu/trac/wiki/CompileAppLinux)
    -   [Android](https://boinc.berkeley.edu/trac/wiki/AndroidBuildApp)
    -   [CUDA and OpenCL](https://boinc.berkeley.edu/trac/wiki/GPUApp)
-   [Debugging applications](https://boinc.berkeley.edu/trac/wiki/AppDebug)
    -   [Windows](https://boinc.berkeley.edu/trac/wiki/AppDebugWin)
    -   [Android](https://boinc.berkeley.edu/trac/wiki/AppDebugAndroid)
-   [Testing applications](https://boinc.berkeley.edu/trac/wiki/BetaTest)

## Creating a BOINC project[](https://boinc.berkeley.edu/trac/wiki/ProjectMain#CreatingaBOINCproject "Link to this section")

-   [What is a project?](https://boinc.berkeley.edu/trac/wiki/ServerComponents)
    -   [The project URL](https://boinc.berkeley.edu/trac/wiki/MasterUrl)
    -   [Directory structure](https://boinc.berkeley.edu/trac/wiki/ServerDirs)
-   [Setting up a BOINC server](https://boinc.berkeley.edu/trac/wiki/ServerIntro)
    -   [The make_project script](https://boinc.berkeley.edu/trac/wiki/MakeProject)
-   [The project configuration file](https://boinc.berkeley.edu/trac/wiki/ProjectConfigFile)
    -   [Project options](https://boinc.berkeley.edu/trac/wiki/ProjectOptions)
    -   [Daemons](https://boinc.berkeley.edu/trac/wiki/ProjectDaemons)
    -   [Periodic tasks](https://boinc.berkeley.edu/trac/wiki/ProjectTasks)
-   [Adding applications/platforms](https://boinc.berkeley.edu/trac/wiki/XaddTool)
-   [Adding application versions](https://boinc.berkeley.edu/trac/wiki/AppVersionNew)
-   [Administrative web interface](https://boinc.berkeley.edu/trac/wiki/HtmlOps)
-   [Project control](https://boinc.berkeley.edu/trac/wiki/StartTool)
-   [Security issues](https://boinc.berkeley.edu/trac/wiki/SecurityIssues)
    -   [Server security](https://boinc.berkeley.edu/trac/wiki/ProjectSecurity)
    -   [Encryption utility program](https://boinc.berkeley.edu/trac/wiki/KeySetup)
    -   [Code signing](https://boinc.berkeley.edu/trac/wiki/CodeSigning)
-   [Launching your project](https://boinc.berkeley.edu/trac/wiki/ProjectLaunch)
-   [Using Secure Socket Layer (SSL)](https://boinc.berkeley.edu/trac/wiki/SecureHttp)
-   Internals
    -   [The BOINC database](https://boinc.berkeley.edu/trac/wiki/DataBase)
    -   [Other job-processing daemons](https://boinc.berkeley.edu/trac/wiki/BackendPrograms)
    -   [Server-side file deletion](https://boinc.berkeley.edu/trac/wiki/FileDeleter)
    -   [Database purging utility](https://boinc.berkeley.edu/trac/wiki/DbPurge)

## Submitting and handling jobs[](https://boinc.berkeley.edu/trac/wiki/ProjectMain#Submittingandhandlingjobs "Link to this section")

-   [Introduction](https://boinc.berkeley.edu/trac/wiki/JobIntro)
-   [Input and output templates](https://boinc.berkeley.edu/trac/wiki/JobTemplates)
-   Local job submission
    -   [Staging input files](https://boinc.berkeley.edu/trac/wiki/JobStage)
    -   [Submitting jobs locally](https://boinc.berkeley.edu/trac/wiki/JobSubmission)
    -   [Work generators](https://boinc.berkeley.edu/trac/wiki/WorkGeneration)
-   [Local web-based job submission](https://boinc.berkeley.edu/trac/wiki/WebSubmit)
    -   [Per-user file sandbox](https://boinc.berkeley.edu/trac/wiki/FileSandbox)
    -   [Example: LAMMPS](https://boinc.berkeley.edu/trac/wiki/LammpsRemote)
-   [Remote job submission](https://boinc.berkeley.edu/trac/wiki/RemoteOverview)
    -   [Job-based input file management](https://boinc.berkeley.edu/trac/wiki/RemoteInputFiles)
    -   [Remote access to output files](https://boinc.berkeley.edu/trac/wiki/RemoteOutputFiles)
    -   [Job submission, monitoring, and control](https://boinc.berkeley.edu/trac/wiki/RemoteJobs)
    -   [Logging of remote job submission](https://boinc.berkeley.edu/trac/wiki/RemoteLogs)
-   [Job keywords](https://boinc.berkeley.edu/trac/wiki/JobKeywords)
-   Managing multiple job submitters
    -   [Access control and quotas](https://boinc.berkeley.edu/trac/wiki/MultiUser)
    -   [Prioritizing jobs](https://boinc.berkeley.edu/trac/wiki/MultiUserPriority)
-   [Validation](https://boinc.berkeley.edu/trac/wiki/ValidationSummary)
    -   [Standard validators](https://boinc.berkeley.edu/trac/wiki/ValidationIntro)
    -   [Custom validators](https://boinc.berkeley.edu/trac/wiki/ValidationSimple)
    -   [Homogeneous redundancy](https://boinc.berkeley.edu/trac/wiki/HomogeneousRedundancy)
    -   [Homogeneous App Version](https://boinc.berkeley.edu/trac/wiki/HomogeneousAppVersion)
    -   [Adaptive replication](https://boinc.berkeley.edu/trac/wiki/AdaptiveReplication)
-   [Handling completed jobs](https://boinc.berkeley.edu/trac/wiki/AssimilateIntro)
-   [Canceling jobs](https://boinc.berkeley.edu/trac/wiki/CancelJobs)
-   [APIs for job-processing programs](https://boinc.berkeley.edu/trac/wiki/BackendUtilities)
-   [Broadcast and targeted jobs](https://boinc.berkeley.edu/trac/wiki/AssignedWork)
-   [The status of completed jobs](https://boinc.berkeley.edu/trac/wiki/JobStatus)
-   [Single job submission](https://boinc.berkeley.edu/trac/wiki/SingleJob)
-   [Multi-size applications](https://boinc.berkeley.edu/trac/wiki/MultiSize)
-   [Condor/BOINC integration](https://boinc.berkeley.edu/trac/wiki/CondorBoinc)
-   [Pinning jobs to app version numbers](https://boinc.berkeley.edu/trac/wiki/JobPinning)
-   [Assigning credit to jobs](https://boinc.berkeley.edu/trac/wiki/CreditOptions)

## Maintaining a BOINC project[](https://boinc.berkeley.edu/trac/wiki/ProjectMain#MaintainingaBOINCproject "Link to this section")

-   [Trouble-shooting server components](https://boinc.berkeley.edu/trac/wiki/ServerDebug)
-   [Upgrading a project's server software](https://boinc.berkeley.edu/trac/wiki/ToolUpgrade)
    -   [Server software change log](https://boinc.berkeley.edu/trac/wiki/ServerUpdates)
-   [Increasing server capacity](https://boinc.berkeley.edu/trac/wiki/MultiHost)
-   [Log rotation](https://boinc.berkeley.edu/trac/wiki/LogRotate)
-   [Watchdogs](https://boinc.berkeley.edu/trac/wiki/WatchDog)
-   [Stripcharts](https://boinc.berkeley.edu/trac/wiki/StripChart)

## Project web site[](https://boinc.berkeley.edu/trac/wiki/ProjectMain#Projectwebsite "Link to this section")

-   [Customize web site content](https://boinc.berkeley.edu/trac/wiki/WebConfig)
-   [Customize web site appearance with CSS](https://boinc.berkeley.edu/trac/wiki/StyleSheets)
-   [Project-specific preferences](https://boinc.berkeley.edu/trac/wiki/ProjectSpecificPrefs)
-   [Dealing with spam](https://boinc.berkeley.edu/trac/wiki/ProtectionFromSpam)
-   [Creating and managing message boards](https://boinc.berkeley.edu/trac/wiki/WebForum)
-   [Project news](https://boinc.berkeley.edu/trac/wiki/ProjectNews)
-   [Web site translation](https://boinc.berkeley.edu/trac/wiki/TranslateProject)
-   [Badges](https://boinc.berkeley.edu/trac/wiki/BadgeDoc)
-   [Server status page](https://boinc.berkeley.edu/trac/wiki/ServerStatus)
-   [Profile screening](https://boinc.berkeley.edu/trac/wiki/ProfileScreen)
-   [Proof of account ownership](https://boinc.berkeley.edu/trac/wiki/ProofOfOwnership): Lets users prove they are the account owner to external sites)
-   [Caching](https://boinc.berkeley.edu/trac/wiki/WebCache)
-   [Adding a wiki](https://boinc.berkeley.edu/trac/wiki/MediaWiki)
-   [Integration with WordPress](https://boinc.berkeley.edu/trac/wiki/WordPressInt)
-   [Integration with Drupal](https://boinc.berkeley.edu/trac/wiki/DrupalIntegration)

## Communicating with volunteers[](https://boinc.berkeley.edu/trac/wiki/ProjectMain#Communicatingwithvolunteers "Link to this section")

-   [Recruiting and retaining volunteers](https://boinc.berkeley.edu/trac/wiki/VolunteerRecruit)
-   [GUI URLs](https://boinc.berkeley.edu/trac/wiki/GuiUrls)
-   [Notices](https://boinc.berkeley.edu/trac/wiki/ProjectNotices)
-   [Requiring that volunteers accept Terms of Use](https://boinc.berkeley.edu/trac/wiki/TermsOfUse)

## Miscellaneous[](https://boinc.berkeley.edu/trac/wiki/ProjectMain#Miscellaneous "Link to this section")

-   [Accepting donations through PayPal](https://boinc.berkeley.edu/trac/wiki/PayPalDonations)
-   [Blacklisting hosts](https://boinc.berkeley.edu/trac/wiki/BlackList)
-   [Campus-level BOINC projects](https://boinc.berkeley.edu/trac/wiki/VirtualCampusSupercomputerCenter)
-   [Code signing using X509 certificates](https://boinc.berkeley.edu/trac/wiki/CertSig)
-   [Combining BOINC with Grids and clusters](https://boinc.berkeley.edu/trac/wiki/GridIntegration)
-   [Configuring MySQL for BOINC](https://boinc.berkeley.edu/trac/wiki/MysqlConfig)
-   [Controlling account creation](https://boinc.berkeley.edu/trac/wiki/AccountControl)
-   [Export credit data as XML](https://boinc.berkeley.edu/trac/wiki/DbDump)
-   [Importing BOINC-wide teams](https://boinc.berkeley.edu/trac/wiki/TeamImport)
-   [Including opaque data in scheduler request messages](https://boinc.berkeley.edu/trac/wiki/ClientOpaque)
-   [LDAP authentication](https://boinc.berkeley.edu/trac/wiki/LdapSupport)
-   [Per-app credit](https://boinc.berkeley.edu/trac/wiki/PerAppCredit)
-   [User app selection](https://boinc.berkeley.edu/trac/wiki/AppFiltering)
-   [Volunteer storage](https://boinc.berkeley.edu/trac/wiki/VolunteerStorage)
-   [Volunteer data archival](https://boinc.berkeley.edu/trac/wiki/VolunteerDataArchival)
-   [What to do when you run out of database IDs](https://boinc.berkeley.edu/trac/wiki/DbIds)
-   [How to be compliant with GDPR](https://boinc.berkeley.edu/trac/wiki/GdprCompliance)
-   [Simplified registration/download](https://boinc.berkeley.edu/trac/wiki/SimpleAttach)

## Unsupported software[](https://boinc.berkeley.edu/trac/wiki/ProjectMain#Unsupportedsoftware "Link to this section")

-   [RBoinc remote job submission](https://boinc.berkeley.edu/trac/wiki/RemoteJob)