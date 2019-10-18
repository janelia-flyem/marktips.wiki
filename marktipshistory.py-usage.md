marktipshistory.py usage:

```
python marktipshistory.py serverport uuid bodyid todoinstance


serverport = server and port of DVID instanc
uuid = UUID of data
bodyid = ID of the body to find tips for
todoinstance = name of data instance in DVID that will hold the to do items

optional flags:

--version prints the version and quits
```

When the script is finished running, it will print a json object to the screen with the following data:

```
    {
    "status": true or false (success or failure)
    "message": error or success message
    "version": version of marktips 

    # when successful, more data will be included:

    "parameters": dictionary with run parameters
        # should always include:
        "username": username running the script
        "time": time stamp when script output was written, in format '2019-09-09 10:38:32'


    "history": [
        # unsorted list contains a dictionary for each detected previous marktips run
        {
            "time": time stamp when script output was written, in format '2019-09-09 10:38:32'
            "body ID": the ID of the body
            "RoI": the RoI where the to do items were placed
            "excluded RoI": the RoI where to do items were not allowed to be placed
            "count": number of to do items found with this set of run parameters
        }
    ]
    }
```

This script expects that the to do items are in the form placed by marktips.py ([[example here|Example to do item]]).  