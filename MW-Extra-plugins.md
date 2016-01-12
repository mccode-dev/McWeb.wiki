From the MediaWiki extension repository (https://www.mediawiki.org/wiki/Category:All_extensions):
* CrossReference
  * https://www.mediawiki.org/wiki/Extension:CrossReference
  * Simple unpack in extensions folder
  * <pre>require_once "$IP/extensions/CrossReference/CrossReference.php";</pre>
* Math and MathJax
  * https://www.mediawiki.org/wiki/Extension:Math and https://www.mediawiki.org/wiki/Extension:MathJax
  * <pre># Math rendering
require_once "$IP/extensions/Math/Math.php";
# Set MathML as default rendering option;
$wgDefaultUserOptions['math'] = 'mathml';
$wgMathFullRestbaseURL= 'https://api.formulasearchengine.com/';
require_once( "$IP/extensions/MathJax/MathJax.php" );
$wgMathJaxJS = array("/mathjax/MathJax.js?config=default" => "$IP/extensions/MathJax/mwMathJaxConfig.js");
</pre>
* Cite
  * Is already in the default extensions but must be enabled in Localsettings
  * <pre>require_once( "$IP/extensions/Cite/Cite.php" );</pre>
* Other stuff
  * <pre># use parserfunctions extension (used by hide/show template)
require_once( "$IP/extensions/ParserFunctions/ParserFunctions.php" );

# To rename users in a good way without breaking links
require_once("$IP/extensions/Renameuser/Renameuser.php");
</pre>
- Consider making an anonymized version of LocalSettings available...

Stuff below this line did not really work properly...
____________________________________________________


* Try https://www.mediawiki.org/wiki/Extension:PdfBook for rendering all pages as PDF...
  * Only for mediawiki > 1.23 it seems... :-(

OWA from https://github.com/padams/Open-Web-Analytics/ (last semi-functional "official" version was 1.5.2... Let's try with their "bleeding edge" stuff...)

piwik from http://piwik.org