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
