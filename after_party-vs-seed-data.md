Afterparty tasks SHOULD run in production. 
Seed should NOT run in production.

afterparty tasks are run:
1. once in qa (until we delete the db... which has happened and will probably happen again, but which I would rather not do in general)
1. once in staging (until we delete the db... which has happened and will probably happen again, but which I would rather not do in general)
1. once in PROD!
1. on *every* new developer's laptop! (maybe more than once if a developer deletes their database sometimes- which happens often) 

Purposes of afterparty tasks:
1. If data needs to be updated in prod in a way not accomplishable via the UI, afterparty tasks *with tests* are hugely preferable to me updating data in prod by hand in rails console. 
1. afterparty tasks, just like rails migrations, provide a record of what we did and why
1. maybe something else that doesn't come to mind right now?

