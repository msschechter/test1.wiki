1/12/2019 -Switching notes/docs from OneNote to here
Functions to do HTML output for a _type_ of row, tunable for output "device" screen, excel,pdf, print, ?
array[0] is screen array[1] is exel array[2] is PDF


[[_TOC_]]

Directory pointers, April 23 2019
Files located in agmodelsdev-web, APPS/PFM/
See live relations at https://agmodelsdev-web.scm.azurewebsites.net/dev/wwwroot/APPS/PFM/desktopX0dev0.asp


| File | URL |  Directory  | Stylesheet |
|-|--| -- | -|
|desktop.asp|https://agmodelsdev-web.azurewebsites.net/apps/pfm/desktop.asp| CDN x0 | DT_stylesheet |
|desktopMCB.asp|https://agmodelsdev-web.azurewebsites.net/apps/pfm/DesktopMCB.asp| CDN r0 | DT_stylesheet |
|desktopSchechter.asp|https://agmodelsdev-web.azurewebsites.net/apps/pfm/Desktopschechter.asp |CDN X0| zzz | DT_stylesheetDEV |
| desktopSchechterDEV1.asp |https://agmodelsdev-web.azurewebsites.net/apps/pfm/DesktopschechterDEV1.asp |CDN X0| DT_stylesheetDEV1 |
| desktopX0dev0.asp | https://agmodelsdev-web.azurewebsites.net/apps/pfm/DesktopX0dev0.asp|CDN x0dev0 | DT_stylesheetDEVx0dev0 |

Agmodelscdn folders are at:
https://agmodels.visualstudio.com/_git/agmodelscdn

x0dev0 was created on March 5,2019
files newer than that in x0 are:
showStatusPFM.js   march 18 MCB
dispFarm1.js       march 18 MCB
JS_CONTROL_PRM.asp    March 18 MCB

Coped showStatus, dispFarm1 into x0dev0, modified JS_CONTROl to us x0d0 fdispfarm instead of r0
(as per x0 change)



table from "user agent stylesheet" has border-collapse:seperate causing the double borders. 
change to border-collapse:collapse;

showpenresults (whch shows ottom of Month page) is in showstatus2

Modified:
showstatus
showstatus2
drawhome
setup

efjlhvkv