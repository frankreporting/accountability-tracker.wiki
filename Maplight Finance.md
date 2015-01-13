About Maplight Finance
======================

Using the MapLight API, this application retrieves contributions to the six approved statewide measures that appear on the November 2014 ballot and builds charts with the data using [django-bakery](https://github.com/datadesk/django-bakery).

* [Application](https://github.com/SCPR/accountability-tracker/tree/master/maplight_finance)
* [WikiPage](https://github.com/SCPR/accountability-tracker/wiki/Maplight-Finance)
    * [Bootstrapping the application](#bootstraping-the-application)
    * [Fabric commands](#fabric-commands)
* Published content
    * [Prop 1 — the state's big water bond](http://www.scpr.org/news/2014/10/17/47388/election-2014-faq-prop-1-the-state-s-big-water-bon/#finance)
    * [Prop 2 — state budget and rainy day fund](http://www.scpr.org/news/2014/10/17/47410/election-2014-faq-prop-2-state-budget-and-rainy-da/#finance)
    * [Prop 45 — health insurance rate changes](http://www.scpr.org/news/2014/10/17/47468/election-2014-faq-prop-45-health-insurance-rate-ch/#finance)
    * [Prop 46 — doctor drug testing and medical negligence](http://www.scpr.org/news/2014/10/17/47321/election-2014-faq-prop-46-doctor-drug-testing-and/#finance)
    * [Prop 47 — criminal sentencing](http://www.scpr.org/news/2014/10/17/47466/election-2014-faq-prop-47-criminal-sentencing/#finance)
    * [Prop 48 — Indian gaming compacts](http://www.scpr.org/news/2014/10/21/47520/election-2014-faq-prop-48-indian-gaming-compacts/#finance)

Bootstrapping the application
=============================

* Assuming you have [virtualenv](https://virtualenv.pypa.io/en/latest/) and [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) installed... 
* ....

Fabric commands
===============

* ```fab maplight_test```
    * Run available tests for the maplight_finance application
* ```fab data```
    * Management command to retrieve csv links to ballot measure contributions via the MapLight API, process each row and create an instance of the [```InitiativeContributor```](https://github.com/SCPR/accountability-tracker/blob/master/maplight_finance/models.py#L32) model. 
* ```fab build```
    * Using [django-bakery](https://github.com/datadesk/django-bakery), build the [```InitialListView```](https://github.com/SCPR/accountability-tracker/blob/master/maplight_finance/views.py#L41) and the [```InitialDetailView```](https://github.com/SCPR/accountability-tracker/blob/master/maplight_finance/views.py#L41)
* ```fab buildserver```
    * View the baked pages constructed by the build commmand.
* ```fab move```
    * Move the baked pages from the build directory specified for django-bakery to a deploy directory. Both directores are specified in the project settings.