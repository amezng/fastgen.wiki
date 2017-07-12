### Introduction 
Fastgen is a tool to generate random data set for varied use cases like during functional testing and performance testing. 

### Usage 
Download the latest jar from the [release page](https://github.com/amezng/fastgen/releases). Once downloaded the, use the `java -jar /path/to/fastgen-<version>.jar` command to trigger the program.
The following usage options would be displayed.
```bash
fastgen 0.1.0
Usage: fastgen [options]

  --template <json-template>  Json template file path
  --out <output-file>         output path is a required file property
  --config <dataset-config>   Dataset configuration file path
  --rows <Number of records>  Number of samples to be generated
  --help                      prints this usage text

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
2. Mention the output path for the generated data set. Say (/home/sa/data.json)
3. Mention the number of records to be generated . Say 1000
4. If you want the dataset to be generated based on custom input sample, then create a file say `person.conf` with the following content
`dataset.Person.firstName="/home/sa/sample/person.data"`
The `person.data` file must contain only first names in this case separated by new line like 
```
Nathan
John
Jonson
Jensely
Amar
Ahmad
```
5. Once all set, trigger the fastgen program
```
java -jar fast-gen-<version>.jar \
--template /home/sa/template.json \
--out /home/sa/data.json \
--rows 1000 \
--config /home/sa/person.conf
```

 
