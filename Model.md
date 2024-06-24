# Models

## Overview

LookML model files are the backbone of Looker’s data modeling layer. They
define the structure, relationships, and logic of your data, making it easier
to build and maintain your data models. Here's an overview of LookML model
files, their components, and how they are typically used.

### LookML Model File Structure

A LookML model file is a YAML-like file that contains the following key
components:

1. **Connections**: Define the connection to your database.
2. **Explores**: Define the datasets available for analysis. While these can be
   defined in the model file, it makes the code more readable to define them in
   separate files under `/explores/*.explore.lkml` path

3. **Views**: Define the fields and logic for individual tables or logical
   datasets. While these can be defined in the model file, it makes the code
   more readable to define them in separate files under `/views/*.view.lkml`
   path
4. **Joins**: Define how different views are related. these are part of
   `explore` stanzas.
5. **Derived Tables**: Define custom SQL queries to create virtual tables.
   These are part of `view` stanzas
6. **Aggregate Tables**: Define precomputed summaries of data for performance
   optimization. These are part of `explore` stanzas
7. **Access Grants**: Define access permissions for different users or groups.
   These are used in `Explores`, so ideally, the would be declared in the same
   `*.explore.lkml` file

### Example of a LookML Model File

```yaml
include: "/explores/*.explore"
connection: "ny-taxi"
```

### Components Explained

1. **includes**:

```yaml
include: "/explores/*.explore"
```

Include (Import) LookML files. To keep things neat, we only import `explores`
in the `model` file.

Keep in mind that **wildcard** imports are not a good practice in general.
Ideally, you should only import the explores that you are using in the model

2. **Connection**:

```yaml
connection: "ny-taxi"
```

This specifies the database connection to be used for the model. This
connection is created in `<Looker-Server-URL>/admin/next/connections` page

### Conclusion

LookML model files are powerful tools for defining the structure and logic of
your data in Looker. By understanding and utilizing the different components of
LookML, you can create efficient, maintainable, and scalable data models that
meet your organization’s analytical needs.
