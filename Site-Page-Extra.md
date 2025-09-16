[Site Page Extra]( is sa right sidebar-gadget which allows addding of text in the page and in the plugin-side in the CMS.

* It has in newer php8 a small deprecation in AdminSitePageExtra.php line 405. Just replace $content with &$content.
in  function LoadContentDefault($position=null, &$content){