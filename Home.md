Submission for code challenge.  

I added a model to one of my websites to demo the code challenge. Feel free to feel around:

www.eastkin.us/jobs

The tricky part was def. the circular dep validation.  I didn't use active record because I felt like that was against the spirit of the code test.  Recently started a refactor using active record relations if you would like to see it, let me know.

Notes:

Validations are only being run on update action.  So when toying in the demo, create the objects, then update their dependancies.  

Also dependant: :destroy is not set up, so if you want to delete a job, make sure nothing depends on it.  Destroying an object can only be done on it's show page.

