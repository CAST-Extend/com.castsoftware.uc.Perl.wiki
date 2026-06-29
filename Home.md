# 1. Description

This extension provides support for analyzing Perl source code.  

## 1.1 In what situation should you install this extension?

Perl extension provides support for analyzing Perl source code. If your application has Perl source code, you should install this extension.  

# 2. Compatibility

|Core release|Supported|
|---|---|
|v3/8.4.x|Y (from release 2.0.4)|
|v2/8.3.x|Y|

# 3. Prerequisites

Installation of compatible AIP Core release.

# 4. Installation instructions

Perl extension has standard installation as described in CAST documentation under ["Install an Extension"](https://doc.castsoftware.com/display/EXTEND/Install+an+extension)  

# 5. Packaging, delivering and analyzing your source code

Perl extension does not have a discoverer to automatically detect projects and then create analysis units. Therefore once code is delivered, an analysis unit for Perl must be created manually.  

# 6. What results can you expect?

Once the analysis/snapshot generation has completed, you can view the results in standard fashion. The following  **objects** ,  **links** will be displayed in CAST Enlighten. You can view Quality Rules results in dashboard after snapshot.

## 6.1 Objects

|Icon|Description|
|-|-|
|![Perl Project](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.Perl/master/PerlProject.png)|Perl Project.|
|![Perl Program](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.Perl/master/PerlProgram.png)|Perl Program represents each .pl file.|
|![Perl Library](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.Perl/master/PerlLibrary.png)|Perl Library represents each .pm file.|
|![Perl CGI Program](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.Perl/master/PerlCGIProgram.png)|Perl CGI program represents .cgi file with first line as shebang indicating that it is meant for Perl interpreter.|
|![Perl Package/Class](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.Perl/master/PerlPackage.png)|Perl Package/Class.|
|![Perl Package Method](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.Perl/master/PerlPackageMethod.png)|Perl Method that is inside Perl package (class).|
|![Perl Package Constructor](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.Perl/master/PerlPackageConstructor.png)|Perl Package (class) constructor - subroutine with name "new".|
|![Perl Function](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.Perl/master/PerlFunction.png)|Perl Function.|
|![Perl Subroutine](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.Perl/master/PerlSubroutine.png)|Perl Subroutine that is not inside Perl package/class.|

## 6.2 Links

|Source|Link type|Target|
|-|-|-|
|Perl Program|Call|Programs|
|Perl Subroutine/Package Method/Package Constructor|Call (Perform)|Perl Subroutine\Package Method\Package Constructor|
|Perl Program|Call (Perform)|Perl Subroutine|
|All Types|Include|Perl Program/Library|

Note: Call (Perform) links are created based on include links i.e. objects are linked from Perl Library/Program/CGI program/Package (class) which are included using Perl specific include syntax (use, require).

## 6.3 Quality Rules

|ID|QR Title|
|-|-|
|2350120|Perl: Avoid Subroutines with a high Fan-out|
|2350122|Perl: Avoid Subroutines with a high Fan-in|
|2350124|Perl: Avoid Package Methods with a high Fan-out|
|2350126|Perl: Avoid Package Methods with a high Fan-in|
|2350128|Perl: Avoid Programs with a high Fan-out|
|2350130|Perl: Avoid Programs with a high Fan-in|
|2350160|Perl: Avoid Too Many Copy Pasted Artifacts|
|2350180|Perl: Avoid Programs with high Cyclomatic Complexity|
|2350182|Perl: Avoid Package Methods with high Cyclomatic Complexity|
|2350184|Perl: Avoid Subroutines with high Cyclomatic Complexity|
|2350320|Perl: Avoid unreferenced Programs|
|2350322|Perl: Avoid unreferenced Package Methods|
|2350324|Perl: Avoid unreferenced Subroutine|
|2350380|Perl: Naming convention on Program|
|2350382|Perl: Naming convention on Function|
|2350384|Perl: Naming convention on Subroutine|
|2350420|Perl: Avoid code lines longer than 80 characters in Programs|
|2350422|Perl: Avoid code lines longer than 80 characters in Package Methods|
|2350424|Perl: Avoid code lines longer than 80 characters in Subroutines|
|2350440|Perl: Avoid undocumented Programs|
|2350442|Perl: Avoid Programs with a low comment/code ratio|
|2350444|Perl: Avoid undocumented Package Methods|
|2350446|Perl: Avoid Package Methods with a low comment/code ratio|
|2350448|Perl: Avoid undocumented Subroutines|
|2350450|Perl: Avoid Subroutines with a low comment/code ratio| 
|2350860|Perl: Avoid too many Package Methods in a single Package/Class|
|2350862|Perl: Avoid too many Subroutine in a single Program|
|2350880|Perl: Avoid Programs with more then XX Lines of Code|
|2350882|Perl: Avoid Package Methods with more then XX Lines of Code|
|2350884|Perl: Avoid Subroutines with more then XX Lines of Code|  

## 6.4 Sizing Measures

|ID|Title|
|-|-|
|2350000|Number of Perl Programs|
|2350002|Number of Perl Functions|
|2350004|Number of Perl Subroutines|
|2350006|Number of Perl CGI Programs|  
|2350008|Number of Perl Libraries|
|2350010|Number of Perl Packages/Classes|  

## 6.5 File Types Handled

* .pl 

* .pm 

* .cgi

# 7. What's new in 2.0.0

## 7.1 Packaging

**Important:** Earlier versions of the Perl extension changes code in deploy folder itself instead of following standard scheme of using LISA folder. Therefore after upgrade, you will need to repackage the application. Onboarding apps using UA nor UI profiles is not supported. The reason is identical: the common mechanism of all our analyzers including UA/UI based relies on Analysis Units (AU). As of now Console doesn't allow the creation of such AUs manually. It relies exclusively on discoverers that create the AU automatically. Discoverers for UA/UI do not currently exist.

## 7.2 Object Types 

### New Object Types

|Object|Description|
|-|-|
|Perl Package/Class|Perl Package (class)|
|Perl Package Method|Perl subroutine that is inside Perl package (class). Earlier subroutines which were part of Package but were being identified as plain "Perl Subroutine" will now be identified correctly as Perl Package Method.|
|Perl Package Constructor|Perl Package (class) constructor - subroutine with name "new". Earlier subroutines with name "new" which were part of Package but were being identified as plain "Perl Subroutine" will now be identified correctly as Perl Package Constructor.|
|Perl Library|Perl Library represents each .pm file. Earlier pm files as well were being identified as Perl Program. This now will be correctly identified as Perl Library.|
|Perl CGI Program|Perl CGI program represents .cgi file with first line as shebang indicating that it is meant for Perl interpreter. If .cgi file does not contain shebang for Perl will not be identified as Perl CGI program.  |

### Representation of Anonymous Subroutines

From 2.0.0, Perl anonymous subroutines will be identified. These were not being identified earlier. They will be represented by Perl subroutine type and will have name "AnonSubN" where N is serial number incremented starting at 1 in each file.  

### Deprecated Object Types  

The following object types which were present in previous releases are deleted because Perl does not have equivalent constructs to represent them:

* Perl Function  

* Perl Berkeley Subroutine DELETE  

* Perl Berkeley Subroutine GET  

* Perl Berkeley Subroutine PUT  

## 7.3 Links

### New Links

|Link Type|Description|
|-|-|
|Include Link|These links will be created between different Perl artifacts. They are based on standard Perl constructs use and require that are used to include Perl files.|
|Call (Perform)|In addition to standard Perl subroutine call notation, Call (Perform) links will also be created between and to Perl package methods using member access operator (->) and scope resolution operator (::).|

### Change in Link Creation Mechanism

Perl extension uses the Universal Analyzer to analyze Perl files. While creating links, the Universal Analyzer creates links to all artifacts with the same name. In order to limit this behaviour and create correct links, now Call (Perform) links will be created based on included artifacts (Perl program, library, cgi) represented by include links.

## 7.4 Sizing Measures

### New Sizing Measures

The following sizing measures have been added in this release: 

* Number of Perl CGI Programs

* Number of Perl Libraries

* Number of Perl Packages/Classes

## 7.5 Comment Patterns

A new comment pattern identifying end of file doc comment has been added. This will avoid artifacts being identified which are part of comments.  

## 7.6 ESQL Patterns

ESQL patterns have been refined so that less random text is considered as ESQL. This will improve link C/S link creation.  

## 7.7 Pre-processor Changes

* A bug has been fixed where space in deploy path would make pre-processor not work.  
* Now pre-processor does not change the files in deploy folder. Instead, standard mechanism is followed using LISA folder.  

## 7.8 QR Results

2.0.0 is a major release. It adds, changes and fixes multiple points. Because of which, QR results may not be comparable to earlier releases of the Perl extension.  

* Associated value type for QR #235016 "Perl: Avoid Too Many Copy Pasted Artifacts" has been corrected to have type "integer". This fixes inability to download the "List of new violations" in the CAST dashboard.  

## 7.9 File Types

Perl extension no longer parses files of type apg/APG.  

# 8. Known Limitations

* Perl qq or q operator: Currently, qq or q operator is not considered as string. This will be fixed in later version.

# 9. Extension versioning

|Version|Date|Key notes|
|-|-|-|
|1.8.0|22 Feb 2017|-|
|1.9.0|17 Apr 2018|-|
|2.0.0|13 Sep 2019|See https://github.com/CAST-Extend/com.castsoftware.uc.Perl/wiki#7-whats-new-in-200|
|2.0.1|29 Jan 2020|See https://github.com/CAST-Extend/com.castsoftware.uc.Perl/issues/1 - Perl does not support "use somelib()" syntax)|
|2.0.2|7 Apr 2022|-|
|2.0.3|12 Jul 2022|Fixes an issue which was causing inconsistency with results of the rule "235016 - Perl: Avoid Too Many Copy Pasted Artifacts": The total number of checked artifacts was always 0 or not displayed when there were some failed artifacts.|
|2.0.4|25 Mar 2025|Fixes two issues where the extension fails to install: 1) A failure to install with the error "Metric 7124, inconsistent name for parameter #1, name 'Minimum Functional Evolvability' does not match 'Maximum Functional Evolvability'", 2) A failure to install in a Linux/Docker environment.|
|2.1.0| 29 Jun 2026 | Fixes one customer ticket (51120) where an issue was causing an installation error linked to Metric Tree's parameter for Metric 7124. In addition the extension is now compatible with an installation on Linux/Docker. |
