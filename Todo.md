**1) deploy**

  I developed this code as I developed one of my websites, but (long story...) I didn't write it as a stand-alone extension. The goal of this project is to refactor it into a stand-alone extension, which is complete, but I have not refactored the original project to use this extension yet. While I don't expect problems, I consider this to be a work in progress until that is complete.
  
**2) template_caching_yaml_loader**

  The *json_caching_yaml_loader* works pretty well, but I really want to export child templates directly since this would eliminate the need to parse the context prior to rendering, provide the speed benefits of Jinja caching, and also eliminate the cache folders that get injected into the project directories (with the *json_caching_yaml_loader*). Seems like it should be straight-forward, though.

**3) Blueprint-specific template folders**
 
  I personally prefer organizing templates into a single template folder, but recognize that others have their preferences too. This seems doable, although there are some quirks to how Flask handles Blueprint-specific template folders that may have to be worked out.
