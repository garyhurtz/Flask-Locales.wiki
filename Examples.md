# Examples

## Baseline Examples

### Flask *render_template*:

This example is the default Flask render_template, and is included to set a baseline comparison purposes.

Folder structure:

    application/
        routes.py
        templates/
            greeting.html

*greeting.html*:

    <p>Hello World!</p>

in the view function:

    from flask import render_template

    def view_function():
        return render_template('greeting.html')

the result:

    Hello World!

### Flask *render_template* With Blueprints:

Like the preceding example, this example shows the default Flask render_template with Blueprints, and is included as a baseline for comparison purposes.

Folder structure:

    application/
        blueprint/
            routes.py
        templates/
            blueprint/
                greeting.html
            
*blueprint/greeting.html*:

    <p>Hello World!</p>

in the view function:

    from flask import render_template

    def view_function():
        return render_template('blueprint/greeting.html')

the result:

    Hello World!

## Locales Examples

### Basic Setup

This is the basic setup, which is backwards-compatible with default Flask. Note that behavior is identical to that of the Flask example above.

The idea is that upgrading an existing site should require little more than searching & replacing *render_template* with *g.locales.render_template*. Of course, some adjustment may be required if your original directory structure is not compatible.

Folder structure:

    application/
        routes.py
        templates/
            greeting.html
            
*greeting.html*:

    <p>Hello World!</p>

in the view function:

    def view_function():
        return g.locales.render_template('greeting.html')

the result:

    Hello World!
    
### Basic Setup With Blueprints:

As with the preceding example, this extension is also backwards-compatible when using Blueprints, too.

Folder structure:

    application/
        blueprint/
            routes.py
        templates/
            blueprint/
                greeting.html
            
*blueprint/greeting.html*:

    <p>Hello World!</p>

in the view function:
    
    def view_function():
        return g.locales.render_template('blueprint/greeting.html')

the result:

    Hello World!

## Localized Template Examples:

### Basic

Here is the first example that actually uses some capability from the extension. Although you generally won't prepare completely separate documents for each locale, this example demonstrates how one would do so. This also provides a simplified example to give you a feel for how the extension works with the directory structure.

Folder structure:

    application/
        routes.py
        templates/
            en/
                greeting.html
            zh_Hans/
                greeting.html
                
*en/greeting.html*:

    <p>Hello World!</p>

*zh_Hans/greeting.html*:

    <p>你好世界!</p>
    
then the view function can be as simple as:

    def view_function():
        return g.locales.render_template('greeting.html')

the result (g.locales.current == 'en'):

    Hello World!

the result (g.locales.current == 'zh_Hans'):

    你好世界!

Note that no information about the current locale needs to be coded into the view function, and *render_template* is pointed to a path that doesn't even exist, yet the extension is able to select and render localized content.

### Basic with Blueprints:

It works pretty much the same with Blueprints too.

Folder structure:

    application/
        blueprint/
            routes.py
        templates/
            blueprint/
                en/
                    greeting.html
                zh_Hans/
                    greeting.html
                
*blueprint/en/greeting.html*:

    <p>Hello World!</p>

*blueprint/zh_Hans/greeting.html*:

    <p>你好世界!</p>
    
the view function remains very simple, and the extension still knows how select the localized template from within the blueprint template folder.

    def view_function():
        return g.locales.render_template('blueprint/greeting.html')

the result (g.locales.current == 'en'):

    Hello World!

the result (g.locales.current == 'zh_Hans'):

    你好世界!

## Template Inheritance

We have seen how the extension locates templates within the folder structure, so with the basic under our belt let's look at a slightly more realistic example.

This example uses a pattern that leverages Jinja's inheritance capabilities to pass localed content into a template.

Here is the folder structure:

    application/
        routes.py
        templates/
            greeting.html
            en/
                greeting.html
            zh_Hans/
                greeting.html
                
*greeting.html*, which includes some basic [Bootstrap](http://getbootstrap.com/) markup in addition to the variables:

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>{{ greeting }}</p>
            </div>
            
            <div class="paragraph">
                <p>{{ paragraph }}</p>
            </div>
        </div>
    </div> 
   
Next, each *<locale>/greeting.html* looks something like this (obviously, with localized content where applicable):

    {% extends 'greeting.html' %}
    
    {% set greeting = 'Hello World!' %}
    
    {% set paragraph %}
    Imagine a long paragraph of text here
    {% endset %}

In the view function:

    def view_function():
        return g.locales.render_template('greeting.html')

The result (assuming g.locales.current == 'en'):

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>Hello World!</p>
            </div>
            
            <div class="paragraph">
                <p>Imagine a long paragraph of text here</p>
            </div>
        </div>
    </div>

Let's review: there is a master template *greeting.html* at the root level of the *template_folder*, and templates of the same name within each locale folder. *render_template* was told to render a file *greeting.html*, so the extension looked first for a localized template and found one located at *<current_locale>/greeting.html*. This template extends a master template *greeting.html*, however, so Jinja imported the master template, injected the localized content into it, and returned the result.

It is not necessary to give the master and child templates the same name, and deviating from this conventional may be necessary at times. The main requirements are:

1) child templates be given the same names, so that the path localization process can select them correctly, 

2) *render_template* must be passed the name of the **child** template, which will be localized, and

3) the child templates must *extend* a common master template.

IMHO, however, maintaining direct associations between child and master templates, as shown in the example, helps keep everything organized as the project grows.

Note that once the localized templates were found, this pattern leveraged Jinja template inheritance to do the heavy lifting, and therefore this pattern benefits from Jinja caching. This makes this pattern a good choice if the markup in the child templates isn't too much of a burden, such as when a page consists mainly of paragraphs of text.

## Template Inheritance with Blueprints

Here is a repeat of the preceding example, with Blueprints. The key points are that you have to specify the template paths relative to the blueprint sub-folder. Otherwise, all of the same comments apply.

Here is the folder structure:

    application/
        blueprint/
            routes.py
        templates/
            blueprint/
                greeting.html
                en/
                    greeting.html
                zh_Hans/
                    greeting.html
                
*blueprint/greeting.html*:

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>{{ greeting }}</p>
            </div>
            
            <div class="paragraph">
                <p>{{ paragraph }}</p>
            </div>
        </div>
    </div> 
   
Each *blueprint/<locale>/greeting.html* (again, with localized content where applicable):

    {% extends 'blueprint/greeting.html' %}
    
    {% set greeting = 'Hello World!' %}
    
    {% set paragraph %}
    Imagine a long paragraph of text here
    {% endset %}

In the view function:

    def view_function():
        return g.locales.render_template('blueprint/greeting.html')

The result (assuming g.locales.current == 'en'):

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>Hello World!</p>
            </div>
            
            <div class="paragraph">
                <p>Imagine a long paragraph of text here</p>
            </div>
        </div>
    </div>

## Static Context Examples:

We have looked at a few examples of how templates are located within the directory structure, so lets now look at some example for how static contexts are handled.

### Basic

Our first example uses a single master template that is populated with localized content from the *static context*, and uses the following folder structure:

    application/
        routes.py
        context/
            en/
                context.yaml
            zh_Hans/
                context.yaml
        templates/
            greeting.html

Similar to the *templates* folder from previous examples, this example introduces a *context* folder that contains localized sub-directories.

*greeting.html*:

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>{{ greeting }}</p>
            </div>
            
            <div class="paragraph">
                <p>{{ paragraph }}</p>
            </div>
        </div>
    </div> 

context/en/context.yaml:

    greeting: Hello World!
    paragraph: Imagine a long paragraph of text here
    
context/zh_Hans/context.yaml:
    
    greeting: 你好世界!
    paragraph: 想象这里的文字长款
      
In the view function:

    def view_function():
        return g.locales.render_template('greeting.html', 'context.yaml')
        
the result (g.locales.current == 'en'):

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>Hello World!</p>
            </div>
            
            <div class="paragraph">
                <p>Imagine a long paragraph of text here</p>
            </div>
        </div>
    </div>

the result (g.locales.current == 'zh_Hans'):

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>你好世界!</p>
            </div>
            
            <div class="paragraph">
                <p>想象这里的文字长款</p>
            </div>
        </div>
    </div>

So, as with previous examples, the extension was able to locate the correct localized content and render it with the template.

### Basic with Blueprints

This is how it would look with Blueprints:

    application/
        blueprint/
            routes.py
            context/
                en/
                    context.yaml
                zh_Hans/
                    context.yaml
        templates/
            blueprint/
                greeting.html

*blueprint/greeting.html*:

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>{{ greeting }}</p>
            </div>
            
            <div class="paragraph">
                <p>{{ paragraph }}</p>
            </div>
        </div>
    </div> 

blueprint/context/en/context.yaml:

    greeting: Hello World!
    paragraph: Imagine a long paragraph of text here
    
blueprint/context/zh_Hans/context.yaml:

    greeting: 你好世界!
    paragraph: 想象这里的文字长款
      
In the view function:

    def view_function():
        return g.locales.render_template('blueprint/greeting.html', 'blueprint/context.yaml')
        
the result (g.locales.current == 'en'):

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>Hello World!</p>
            </div>
            
            <div class="paragraph">
                <p>Imagine a long paragraph of text here</p>
            </div>
        </div>
    </div>

the result (g.locales.current == 'zh_Hans'):

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>你好世界!</p>
            </div>
            
            <div class="paragraph">
                <p>想象这里的文字长款</p>
            </div>
        </div>
    </div>

## Common Context

### Basic

So, you basically work with the static context just as you would with templates. But, with one exception, the common context.

As discussed earlier, the common context is a single file that contains all localized content, organized under keys that correspond to each supported locale.

The folder structure:

    application/
        routes.py
        context.yaml
        templates/
            greeting.html
            
context.yaml:
    
    a: few
    common: variables

    en:
      greeting: Hello World!
      paragraph: Imagine a long paragraph of text here

    zh_Hans:
      greeting: 你好世界!
      paragraph: 想象这里的文字长款
   
In the view function:

    def view_function():
        return g.locales.render_template('greeting.html', 'context.yaml')
        
the result (g.locales.current == 'en'):

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>Hello World!</p>
            </div>
            
            <div class="paragraph">
                <p>Imagine a long paragraph of text here</p>
            </div>
        </div>
    </div>

the result (g.locales.current == 'zh_Hans'):

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>你好世界!</p>
            </div>
            
            <div class="paragraph">
                <p>想象这里的文字长款</p>
            </div>
        </div>
    </div>
    
So, what happened here? First, the extension looked for localized content under the *context_folder*, but none exists so it eventually loads *context.yaml* directly from the root folder. When this happens, the extension recognizes that it is loading a common context, and treats it slightly differently. As mentioned above, if it finds a key that corresponds to the current locale, variables under that key are "promoted" to the root level so that the template can access them. In this example, the *common context* gets transformed into this:

    a: few
    common: variables
    greeting: Hello World!
    paragraph: Imagine a long paragraph of text here
      
    en:
      greeting: Hello World!
      paragraph: Imagine a long paragraph of text here

    zh_Hans:
      greeting: 你好世界!
      paragraph: 想象这里的文字长款

then gets passed to the template. The template contains *greeting* and *paragraph* variables, which can now be populated.

Note that no information was lost in the process, although common variables will get overwritten by localized variables with the same keys, if they exist. Templates are still able to directly reference variables from any locale, i.e. {{ zh_Hans.greeting }}.
    
### Basic with Blueprints

Here is how the previous example would look if the project were to use Blueprints:

Folder structure:

    application/
        blueprint/
            routes.py
            context.yaml
        templates/
            blueprint/
                greeting.html
            
context.yaml:

    a: few
    common: variables

    en:
      greeting: Hello World!
      paragraph: Imagine a long paragraph of text here

    zh_Hans:
      greeting: 你好世界!
      paragraph: 想象这里的文字长款

In the view function:

    def view_function():
        return g.locales.render_template('blueprint/greeting.html', 'blueprint/context.yaml')
        
the result (g.locales.current == 'en'):

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>Hello World!</p>
            </div>
            
            <div class="paragraph">
                <p>Imagine a long paragraph of text here</p>
            </div>
        </div>
    </div>

the result (g.locales.current == 'zh_Hans'):

    <div class="row">
        <div class="col-md-offset-3 col-md-6">
            <div class="greeting">
                <p>你好世界!</p>
            </div>
            
            <div class="paragraph">
                <p>想象这里的文字长款</p>
            </div>
        </div>
    </div>
    
# TODO List

1) deploy

  I developed this code as I developed one of my websites, but (long story...) I didn't write it as a stand-alone extension. The goal of this project is to refactor it into a stand-alone extension, which is complete, but I have not refactored the original project to use this extension yet. While I don't expect problems, I consider this to be a work in progress until that is complete.
  
2) template_caching_yaml_loader

  The *json_caching_yaml_loader* works pretty well, but I really want to export child templates directly since this would eliminate the need to parse the context prior to rendering, provide the speed benefits of Jinja caching, and also eliminate the cache folders that get injected into the project directories (with the *json_caching_yaml_loader*). Seems like it should be straight-forward, though.

3) Blueprint-specific template folders
 
  I personally prefer organizing templates into a single template folder, but recognize that others have their preferences too. This seems doable, although there are some quirks to how Flask handles Blueprint-specific template folders that may have to be worked out.
