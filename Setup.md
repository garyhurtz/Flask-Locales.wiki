# Setup

Flask extensions can be set up several ways, but in general looks something like this:

    from flask import Flask
    from Locales import Locales
    
    class CONFIG(object):
    
        # required to enable sessions in Flask
        # obviously, change to something more secret
        SECRET_KEY = u'0123456789'
        
        # the locales that are supported in this application
        # formatted as (name, tag) pairs
        # name is the internal reference to each locale
        # tag is the representation of this locale in views
        LOCALES = [
            (u'en', u'EN'),
            (u'zh_Hans', u'中文')
        ]
        
    app = Flask(__name__, template_folder='templates')
    app.config.from_object(CONFIG)
    
    Locales(app)

After applying the extension, the API is available in view functions at *g.locales*.