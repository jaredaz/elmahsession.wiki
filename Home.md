This branch builds on work by James Manning to log session variables when an exception is encountered. Some changes were made to display this nicely in the Elmah 2.0 architecture.

Please note, The Samples\elmah.config and Samples\web.config are somewhat dated and give incorrect namespace for several of the references. IE:

    <section name="errorLog" requirePermission="false" type="Elmah.ErrorLogSectionHandler, Elmah">
    </section>
should actually be

    <section name="errorLog" requirePermission="false" type="Elmah.ErrorLogSectionHandler, Elmah.AspNet">
    </section>
Note how the Elmah namespace for errorLog has changed to Elmah.AspNet

View how the output looks: 
![](http://i.imgur.com/KGpeW8l.png)
