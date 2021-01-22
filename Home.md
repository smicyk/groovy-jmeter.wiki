### Plan

- [plan](https://github.com/smicyk/groovy-jmeter/wiki/reference#plan) - defines 'Test Plan' element 

### Group

- [group](https://github.com/smicyk/groovy-jmeter/wiki/reference#group) - defines users group ('Thread Group') element

### Samplers

- [http](https://github.com/smicyk/groovy-jmeter/wiki/reference#http) - defines 'HTTP Request' sampler
- [ajp](https://github.com/smicyk/groovy-jmeter/wiki/reference#ajp) - defines 'AJP Request' sampler
- [debug](https://github.com/smicyk/groovy-jmeter/wiki/reference#debug) - defines 'Debug' sampler
- [flow](https://github.com/smicyk/groovy-jmeter/wiki/reference#flow) - defines 'Flow Control Action' sampler
- [jsrsampler](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrsampler) - defines 'JSR223' sampler

### Config

- [authorizations](https://github.com/smicyk/groovy-jmeter/wiki/reference#authorizations) - defines 'Authorization' config element
- [authorization](https://github.com/smicyk/groovy-jmeter/wiki/reference#authorization) - defines single authorization entry
- [variables](https://github.com/smicyk/groovy-jmeter/wiki/reference#variables) - defines 'User Defined Variables' config element
- [variable](https://github.com/smicyk/groovy-jmeter/wiki/reference#variable) - defines single user variable
- [cache](https://github.com/smicyk/groovy-jmeter/wiki/reference#cache) - defines 'HTTP Cache Manager' config element
- [cookies](https://github.com/smicyk/groovy-jmeter/wiki/reference#cookies) - defines 'HTTP Cookie Manager' config element
- [cookie](https://github.com/smicyk/groovy-jmeter/wiki/reference#cookie) - defines single cookie element
- [login](https://github.com/smicyk/groovy-jmeter/wiki/reference#login) - defines 'Login Config Element' config element
- [csv](https://github.com/smicyk/groovy-jmeter/wiki/reference#csv) - defines 'CSV Data Set Config' config element
- [random](https://github.com/smicyk/groovy-jmeter/wiki/reference#random) - defines 'Random Variable' config element
- [counter](https://github.com/smicyk/groovy-jmeter/wiki/reference#counter) - defines 'Counter' config element
- [headers](https://github.com/smicyk/groovy-jmeter/wiki/reference#headers) - defines 'HTTP Header Manager' config element
- [header](https://github.com/smicyk/groovy-jmeter/wiki/reference#header) - defines single header
- [defaults](https://github.com/smicyk/groovy-jmeter/wiki/reference#defaults) - defines 'HTTP Request Defaults' config element

### Controllers

- [loop](https://github.com/smicyk/groovy-jmeter/wiki/reference#loop) - defines 'Loop' controller
- [for_each](https://github.com/smicyk/groovy-jmeter/wiki/reference#for_each) - defines 'ForEach' controller
- [execute](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute) - defines generic execution controller (includes 'If', 'While', 'Once Only' and others)
- [execute_order](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_order) - defines 'Random Order' controller
- [execute_switch](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_switch) - defines 'Switch' controller
- [execute_percent](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_percent) - defines 'Throughput (Percent)' controlle
- [execute_total](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_total) - defines 'Throughput (Total)' controller
- [execute_while](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_while) - defines 'While' controller
- [execute_if](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_if) - defines 'If' controller
- [execute_once](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_once) - defines 'Once Only' controller
- [execute_runtime](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_runtime) - defines 'Runtime' controller
- [execute_interleave](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_interleave) - defines 'Interleave' controller
- [execute_random](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_random) - defines 'Random' controller
- [include](https://github.com/smicyk/groovy-jmeter/wiki/reference#include) - defines 'Include' controller
- [section](https://github.com/smicyk/groovy-jmeter/wiki/reference#section) - defines 'Critical Section' controller
- [simple](https://github.com/smicyk/groovy-jmeter/wiki/reference#simple) - defines 'Simple' controller
- [transaction](https://github.com/smicyk/groovy-jmeter/wiki/reference#transaction) - defines 'Transaction' controller

### Listeners

- [backend](https://github.com/smicyk/groovy-jmeter/wiki/reference#backend) - defines 'Backend Listener' element
- [aggregate](https://github.com/smicyk/groovy-jmeter/wiki/reference#user-content-aggregate---defines-aggregate-report-element) - defines 'Aggregate Report' element
- [summary](https://github.com/smicyk/groovy-jmeter/wiki/reference#summary) - defines 'Summary Report' element
- [jsrlistener](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrlistener) - defines 'JSR223 Listener' element

### Assertions

- [assert_response](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_response) - defines 'Response Assertion' element
- [assert_duration](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_duration) - defines 'Duration Assertion' element
- [assert_size](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_size) - defines 'Size Assertion' element
- [assert_md5hex](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_md5hex) - defines 'MD5Hex Assertion' element
- [assert_json](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_json) - defines 'JSON Assertion' element
- [assert_xpath](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_xpath) - defines 'XPath Assertion' element
- [check_request](https://github.com/smicyk/groovy-jmeter/wiki/reference#check_request) - defines simplified version of request assertions
- [check_response](https://github.com/smicyk/groovy-jmeter/wiki/reference#check_response) - defines simplified version of response assertions
- [check_size](https://github.com/smicyk/groovy-jmeter/wiki/reference#check_size) - defines a simplified version of 'Size Assertion' element
- [jsrassertion](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrassertion) - defines 'JSR223 Assertion' element

### Extractors

- [extract_css](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_css) - defines 'CSS Selector Extractor' element
- [extract_json](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_json) - defines 'JSON Extractor' element
- [extract_regex](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_regex) - defines 'Regular Expression Extractor' element

### Postprocessors

- [jsrpostprocessor](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrpostprocessor) - defines 'JSR223 PostProcessor' element

### Preprocessors

- [jsrpreprocessor](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrpreprocessor) - defines 'JSR223 PreProcessor' element

### Timers

- [timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#timer) - defines 'Constant Timer' element
- [uniform](https://github.com/smicyk/groovy-jmeter/wiki/reference#uniform) - defines 'Uniform Timer' element<
- [jsrtimer](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrtimer) - defines 'JSR223 Timer' element

### Others

- [insert](https://github.com/smicyk/groovy-jmeter/wiki/reference#insert) - defines insert element for external script
- [params](https://github.com/smicyk/groovy-jmeter/wiki/reference#params) - defines parameters for 'HTTP Request' sampler
- [param](https://github.com/smicyk/groovy-jmeter/wiki/reference#param) - defines single parameter for 'HTTP Request' sampler
- [body](https://github.com/smicyk/groovy-jmeter/wiki/reference#body) - defines body for 'HTTP Request' sampler
- [arguments](https://github.com/smicyk/groovy-jmeter/wiki/reference#arguments) - defines user variables element inside a test plan
- [argument](https://github.com/smicyk/groovy-jmeter/wiki/reference#argument) - defines single user variable in arguments

