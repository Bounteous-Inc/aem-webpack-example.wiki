By default, you have to run a Maven build in order to deploy code changes to a (local) AEM instance. Because Maven builds can take multiple seconds or minutes, it's recommended not having to run them for certain changes, especially  in XML, HTML, JavaScript and CSS files.

There are multiple ways to achieve this, for example:
* Develop code in Brackets editor with Adobe's [AEM Brackets Extension](https://helpx.adobe.com/experience-manager/6-3/sites/developing/using/aem-brackets.html)
* Use [AEM Front](https://kevinw.de/aem-front/) which combines aemsync & BrowserSync modules
* Use the original [aemsync](https://www.npmjs.com/package/aemsync) module