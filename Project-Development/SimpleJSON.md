# SimpleJSON - How we read and modify JSON files

[[_TOC_]]

## How to install
Link to [SimpleJSON](https://github.com/Bunny83/SimpleJSON) by [Bunny83](https://github.com/Bunny83)  
Clone the repository or download it from GitHub into your Unity project under the following path:

`Project/Assets/plugins/`

Unzip the file if necessary.

## Using SimpleJSON
In a C# script where you plan to use this feature you will need to include the plugin at the top of the script.

`using SimpleJSON;`

Files are generally accessed relative to the project directory

``` C#
JSONNode node;
using (StreamReader r = new StreamReader("Assets/JSON/buildings.json"))
    {
    //read in the json
    json = r.ReadToEnd();

    //reformat the json into dictionary style convention
    node = JSON.Parse(json);
}
```

Once you have read in the JSON you can modify it in the traditional way you would expect to be able to in programming languages like Python and JavaScript.

``` C#
// If the JSON looks like this: {"A":1, "B":2, "C":3}
// Using SimpleJSON we can now access B's value how you would expect
item = node["B"].Value;
```

To write to file, all we need is one line specifying the path we want to store the file in and the file contents.
We can get the file contents by converting the JSONNode using its ToString() method.

``` C#
//Application.dataPath returns the `Project/Assets/` directory
File.WriteAllText(Application.dataPath + "/JSON/buildings.json", node.ToString());
```

## Why we are using SimpleJSON
The standard way C#, Unity's native language, handles .json files in a more complex manner compared to most other languages. Generally JSON is very standard in how data is accessed and stored, however, in C#, you are required to create a class which has appropriate fields to hold the file data. Whilst this is not overly complicated, it is certainly faster to program and more intuitive to use SimpleJSON. Furthermore, we can now be much more flexible in terms of the data we receive as we will not have to update a Unity class in order to receive the data correctly if we ever should modify the data stored in a .json file.