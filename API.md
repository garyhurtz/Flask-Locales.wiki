
# API

## Properties

### *current*

Get the name of the current locale.

At the start of each request, Locales checks the *session* to see if a locale has been set. If not (such as on the first request of a new session) the extension attempts to find the best match based on browser settings. If a best match cannot be identified, the default locale (as specified in the application config) is used. This behavior ensures that *current* always stores a valid locale.
        
### *next*

Return the name of the next locale, as defined in application config. This is useful in applications that use *toggle()* to iterate through available locales.

### *default*

Return the name of the default locale

## Methods

### *toggle()*

Transition to the next locale, in the order defined in the application configuration. Convenient if you use a simple toggle button to iterate through available locales.

### *render_template(template_name_or_list, static_context=None, \**context)*

A wrapper around Flask's *render_template* function, which imports localized content when it is available, and falls back to the default Flask *render_template* function when it isn't.

#### **template_name_or_list**:
 
Per Flask default, templates are organized within *template_folder*, as defined in the app configuration. Localized templates are organized within sub-folders of *template_folder*, with each sub-folder corresponding to a unique locale.
 
Given a template name, the extension first attempts to retrieve the template from within a localized template folder, then if the template is not found falls back to the default Flask behavior. In other words, extension attempts to retrieve the template from the following locations, and in the following order:

<table>
<tr>
<th>If Blueprints are not used</th>
<th>If Blueprints are used</th>
</tr>
<tr>
<td>template_folder/current_locale/template_name</td> 
<td>template_folder/blueprint/current_locale/template_name</td>
</tr>
<tr>
<td>template_folder/template_name</td> 
<td>template_folder/blueprint_name/template_name</td>
</tr>
</table>
    
Note that *template_folder* is specified for completeness, but template paths are specified relative to the *template_folder*. The search terminates as soon as the first template is found.

Like Flask's *render_template*, the extension also accepts a list of template names. When a list of template names is passed, the extension will search for each *localized* template first, then fall back to each given template name if none is found.

Note the following:

1) This extension does not currently support Blueprint-specific template folders, although it may in the future.

2) In order to resolve template paths correctly, templates must reside at the root level of each locale sub-folder.
 
#### **static_context**

Generally speaking, Jinja templates contain pseudo-static information and, optionally, some *variables* that get populated with values from the context dictionary when the template is rendered.

In addition to supporting localized content within the templates themselves, this extension also supports passing localized content to the template when it is rendered. This content is loaded from files on the local filesystem and passed to templates when they render, and is referred to as the *static_context* in order to differentiate it from the (dynamic) context.

To be more specific, the **static_context** keyword argument is an optional string parameter that specifies the path from which you wish to load localized content. This path is specified relative to the *context* folder, which exists at the root level of the project directory. Just like templates, the extension modifies this path in order to load localized content, if it is available, as shown on the following table:

<table>
<tr>
<th>If Blueprints are not used</th>
<th>If Blueprints are used</th>
</tr>
<tr>
<td>context_folder/current_locale/context_path</td> 
<td>context_folder/blueprint/current_locale/context_path</td>
</tr>
<tr>
<td>context_folder/context_path</td> 
<td>context_folder/blueprint_name/context_path</td>
</tr>
<tr>
<td>context_path</td> 
<td>context_folder/context_path</td>
</tr>
</table>

This table specifies the *context_folder* to be explicit, but paths are specified relative to this folder.

##### *common context*

The preceding table indicates that the context search path is the same as that used for templates, but consists of one additional step; the extension allows the *static_context* to be specified as a single file located at the root level of the application or blueprint. In some cases defining all localized content within a single file, rather than organizing it within a localized directory structure, can have advantages so the extension makes this option available. This case is referred to as a *common context*, since all localized content is contained within a common file.

So how does this work? First, the file should be organized like this:

    key: value pairs that are available to all locales
   
    <locale 1>:
   
      key: value pairs that are available when <locale 1> renders
     
    <locale 2>:
   
      key: value pairs that are available when <locale 2> renders

Next, when a common context is loaded, the extension loads the file, then promotes any key: value pairs under the current locale to the root level before the context is passed to the template. That's about it, although there are a few things to point out:

* Keys from the current locale take precedence over common keys, meaning that common keys will be replaced by localized keys, if present.

* Although variables from the current locale are promoted to the top level, all locale information remains available. It is therefore possible to render a value from a specific locale doing something like {{ zh_Hans.greeting }}.

* Common context requires loading all localized content for all locales, every time the template is rendered. This can have an impact on speed and efficiency, so common context is generally most appropriate:

  1) in the early stages of developing a page (during mock-ups, etc) when developer time is more important than rendering speed, 
  
  2) when there is only a small amount of localized content, so organizing into separate files doesn't make sense, or 
  
  3) for low-traffic pages where there may not be much benefit to optimizing.

We will take a look at a few examples below that should help clarify everything.

**context**

Of course, there is also dynamic information that can change from request to request, which is referred to as the *context* in order to remain consistent with Flask naming conventions. The extension treats the *context* identically to Flask.

### *load(path)*

Load context information from path.

## Template Globals

### current_locale()

Return the name of the current locale.

### next_locale_tag()

Return the tag for the next locale. This is useful for functions that use the *toggle* functionality.

## Template Filters

### tag(locale)

Return the tag corresponding to *locale*, as defined in the LOCALES property of the application config.

# Context Loaders

Context loaders are functions that:

1) take a path string, and

2) return the context as a Python dictionary

Locales ships with few context loaders, and custom context loaders can be added as needed to support other file formats. Current built-in context loaders include:

* **yaml_loader** - the default loader, loads content from yaml files (assumes \*.yaml suffix). YAML provides a relatively user-friendly format for defining localized content, but parses relatively slowly so this loader may not be suitable for high-traffic sites. You can learn more about YAML [here](http://yaml.org/).

* **json_loader** - an alternative loader, which has a less user-friendly file format, but parses significantly faster (~50x faster, in my tests). This loader is very useful if your workflow uses external code to generate the localized content files. You can generate them in any way you like, then export them as JSON into the appropriate directories. You can learn more about JSON [here](http://www.json.org/).

* **json_caching_yaml_loader** - an alternate loader for people who like YAML, but want better performance. Benefits from YAML as a user interface, but caches the content in JSON format to benefit from it's improved parsing speed. This is the recommended loader, but is not used by default since it generates cache folders.

Context loaders are pretty simple, for example here is the JSON loader:

    def load_json(cls, path):

        with codecs.open(os.path.join(current_app, path)) as infile:
            context = json.load(infile)

        return context

And you can apply it when you set up your app like this:

    Locales(app)
    Locales.context_loader = load_json

Context loaders are applied as class methods, which explains why you need the *cls* reference as the first argument. This also provides access to the class, if you need it within the loader.

Next, you pass the loader the path to the file to load. Path localization, etc is handled for you before the loader is called, so all you need to do is load the requested file and return the content.
