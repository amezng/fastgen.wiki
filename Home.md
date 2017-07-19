### Introduction 
Fastgen is a tool to generate random data set for varied use cases like during functional testing and performance testing. 

### Usage 
Download the latest jar from the [release page](https://github.com/amezng/fastgen/releases). Once downloaded the, use the `java -jar /path/to/fastgen-<version>.jar` command to trigger the program.
The following usage options would be displayed.
```bash
fastgen 0.2.1
Usage: fastgen [options]

  --template <json-template>  Template file path
  --out <uri>                 Output URI
  --config <config>           Dataset configuration file path
  --rows <Number of records>  Number of samples to be generated
  --help                      Prints the usage.

```

### Example
1. Create a file template.json with the following content.
```js
{
	"name" : "${Person.firstName}",
	"age" : ${Person.age} ,
	"city" : "${Location.city}"
	"email" : "${Contact.email}"
}
```
2. Mention the output uri of the Sink, where the generated data needs to be stored. Refer [Sink](Using-Sink) for more details.
3. Mention the number of records to be generated . Say 1000
4. If you want the dataset to be generated based on custom input sample, then create a file say `person.conf` with the following content
`dataset.Person.firstName="/home/sa/sample/person.data"`

The `person.data` file must contain only first names separated by new line. See below
```
Nathan
John
Jonson
Amar
Ahmad
```
5. Once all set, trigger the fastgen program
```
java -jar fast-gen-<version>.jar \
--template /home/sa/template.json \
--out file:/home/sa/data.json \
--rows 1000 \
--config /home/sa/person.conf
```

 
