# **Elasticsearch Type Mapper**
When trying to bulk import data into [Elasticsearch](https://www.elastic.co/) version 6 and above. An auto mapper is triggered that would create an index, type and fields. The types of the fields are determined by the first element elastic search sees. From this [issue](https://discuss.elastic.co/t/cannot-be-changed-from-type-float-to-long/147710/3), when for example, the first field value is 9, and subsequent values are say 1.3, 5.7 and so on, Elasticsearch would map the value field to an integer and not a float. This will cause all subsequent inserts after the field type has been assigned to fail.
What this library seeks to do is create field type mapping as per what the user wants so as to allow bulk imports to complete without failing.

## **Building**
1. Make sure you have [docker](https://docs.docker.com/install/#supported-platforms) installed
2. Clone the repo 
3. Run `docker-compose build` in the root folder
 Run `docker run elastictypemapper -h` to see the available 
 
### **Usage with MySql**
Elastic Type Mapper uses 
