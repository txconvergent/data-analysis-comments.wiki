Welcome to the data-analysis-comments wiki!

Here are some useful tips


## Deploying Cloud Functions

Here is the command to deploy a cloud function
```
gcloud functions deploy "function_name" \
--runtime=python37 --trigger-http --entry-point="handler_name" --project=comments-233718
```
`"function_name"` is the name you want to give to the Google Cloud Function.

`"handler_name"` is the name of the actual python function in your `main.py` file

**Be sure to execute this command in the same directory as your main.py file!**

Otherwise Google will yell at you that it can't find the main.py file.