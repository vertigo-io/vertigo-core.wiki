# Vertigo

A Simple Java Starter  kit for **real-life projects**.

Its main purpose is to publish simple and homogeneous APIs over more complex libraries.


# Modules
__Vertigo__ is split into modules.  

<table><tbody>
<tr><td><a href="#vertigo-core">vertigo-core</a></td>
<td><a href="#vertigo-commons">vertigo-commons</a></td>
<td><a href="#vertigo-dynamo">vertigo-dynamo</a></td>
<td><a href="#vertigo-persona ">vertigo-persona </a></td></tr><tr>
<td><a href="#vertigo-quarto ">vertigo-quarto </a></td>
<td><a href="#vertigo-vega">vertigo-vega</a></td></td>
<td><a href="#vertigo-studio">vertigo-studio</a></td>
<td><a href="#vertigo-ccc">vertigo-ccc</a></td></td></tr><tr>
<td><a href="#vertigo-bundle">vertigo-bundle</a></td>
<td><a href="#vertigo-parent">vertigo-parent</a></td></td>
<td><a href="#Licence">License</a></td><td></td>
</tr></tbody></table>

## vertigo-core
Build and configure your own modules with 

* a set of useful elements such as assertion, option
* a fast, simple and lightweight Dependency Injection
 

## vertigo-commons
A set of common tools 

* __analytics__ : track your process calls, time & errors
* __cache__ : keep your objects in memory to improve performance
* __codec__ : transform an object into another. (main builtin : HTML, SHA1, Base64, Compress, Serialize) 
* __config__ : read configuration resources (overridable, externalizable, aggregate multiple configs)
* __parser__ : a simple parser for your [DSL](http://en.wikipedia.org/wiki/Domain-specific_language)
* __resource__ : a simple access to resources (builtin : lookup into classpath, webapp, filesystem with relative or absolute path)
* __script__ : execute String like script (because sometimes you need to merge code and data)


## vertigo-dynamo
A simple data access to your sql/nosql database, including search patterns.
  
* __collections__ : collections tools (builtin : fulltext indexation, facetting, filtering)   
* __database__ : databases handlers (builtin : Oracle, MSSql, Postgresql, Hsql, H2, Hibernate)
* __domain__ : top-2-bottom POJO to simplify layers communications from Database to GUI/WS
* __environment__ : initialize your components from different sources (builtin : powerdesigner, DSL, Java annotations)
* __export__ : export collections and object to useful files formats (builtin : CSV, PDF, RTF, XLS)
* __file__ : manage file's creation
* __kvdatastore__ : key/value datastore
* __node__ : node of worker for distributed operations
* __persistence__ : simple persistence layer access (builtin : route by object type, CRUD operations, NN operations, SearchServer integration)
* __search__ : simple search API
* __task__ : manage your tasks
* __transaction__ : simple transaction management 
* __work__ : process, schedule or distribute your task


## vertigo-persona 
A simple managment of users, not only technical.

* __security__ : userSession and security tools to check resources access (by user roles and/or datas properties)   


## vertigo-quarto 
Publishing management.

* __converter__ : as it says : convert your documents from one format to another
* __publisher__ : lightweight publisher tool. Produce documents from a user's defined template and application's data. Templates are really easy to modified because they just are ODT or DOCX with tags.


## vertigo-vega
Push your apps to others.

* __[[rest|Vertigo-vega---rest]]__ : Add a rest access to your application. Mainly oriented for production-ready Single-Page-Application. And production's security ready.
* Convention name on [routes](routes)

## vertigo-studio
Model Driven  Architecture

Tools to generate sources, sql, multilingual properties...

## vertigo-ccc
Command & Control Center

Have a total control of your cluster by a json API

 * Config : list and stats about your modules 
 * System : check health of your system   
  

## vertigo-bundle
A bundle of all these modules


## vertigo-parent
just the parent pom

-----
# License
                Copyright (C) 2014, KleeGroup, direction.technique@kleegroup.com (http://www.kleegroup.com)
                KleeGroup, Centre d'affaire la Boursidiere - BP 159 - 92357 Le Plessis Robinson Cedex - France
                
                Licensed under the Apache License, Version 2.0 (the "License");
                you may not use this file except in compliance with the License.
                You may obtain a copy of the License at
                
                http://www.apache.org/licenses/LICENSE-2.0
                
                Unless required by applicable law or agreed to in writing, software
                distributed under the License is distributed on an "AS IS" BASIS,
                WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
                See the License for the specific language governing permissions and
                limitations under the License.