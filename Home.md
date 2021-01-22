### Plan

- [plan](reference#plan) - defines 'Test Plan' element 

### Group

- [group](reference#group) - defines users group ('Thread Group') element

### Samplers

- [http](reference#http) - defines 'HTTP Request' sampler
- [ajp](reference#ajp) - defines 'AJP Request' sampler
- [debug](reference#debug) - defines 'Debug' sampler
- [flow](reference#flow) - defines 'Flow Control Action' sampler
- [jsrsampler](reference#jsrsampler) - defines 'JSR223' sampler

### Config

- [authorizations](reference#authorizations) - defines 'Authorization' config element
- [authorization](reference#authorization) - defines single authorization entry
- [variables](reference#variables) - defines 'User Defined Variables' config element
- [variable](reference#variable) - defines single user variable
- [cache](reference#cache) - defines 'HTTP Cache Manager' config element
- [cookies](reference#cookies) - defines 'HTTP Cookie Manager' config element
- [cookie](reference#cookie) - defines single cookie element
- [login](reference#login) - defines 'Login Config Element' config element
- [csv](reference#csv) - defines 'CSV Data Set Config' config element
- [random](reference#random) - defines 'Random Variable' config element
- [counter](reference#counter) - defines 'Counter' config element
- [headers](reference#headers) - defines 'HTTP Header Manager' config element
- [header](reference#header) - defines single header
- [defaults](reference#defaults) - defines 'HTTP Request Defaults' config element

### Controllers

- [loop](reference#loop) - defines 'Loop' controller
- [for_each](reference#for_each) - defines 'ForEach' controller
- [execute](reference#execute) - defines generic execution controller (includes 'If', 'While', 'Once Only' and others)
- [execute_order](reference#execute_order) - defines 'Random Order' controller
- [execute_switch](reference#execute_switch) - defines 'Switch' controller
- [execute_percent](reference#execute_percent) - defines 'Throughput (Percent)' controlle
- [execute_total](reference#execute_total) - defines 'Throughput (Total)' controller
- [execute_while](reference#execute_while) - defines 'While' controller
- [execute_if](reference#execute_if) - defines 'If' controller
- [execute_once](reference#execute_once) - defines 'Once Only' controller
- [execute_runtime](reference#execute_runtime) - defines 'Runtime' controller
- [execute_interleave](reference#execute_interleave) - defines 'Interleave' controller
- [execute_random](reference#execute_random) - defines 'Random' controller
- [include](reference#include) - defines 'Include' controller
- [section](reference#section) - defines 'Critical Section' controller
- [simple](reference#simple) - defines 'Simple' controller
- [transaction](reference#transaction) - defines 'Transaction' controller

### Listeners

- [backend](reference#backend) - defines 'Backend Listener' element
- [aggregate](reference#user-content-aggregate---defines-aggregate-report-element) - defines 'Aggregate Report' element
- [summary](reference#summary) - defines 'Summary Report' element
- [jsrlistener](reference#jsrlistener) - defines 'JSR223 Listener' element

### Assertions

- [assert_response](reference#assert_response) - defines 'Response Assertion' element
- [assert_duration](reference#assert_duration) - defines 'Duration Assertion' element
- [assert_size](reference#assert_size) - defines 'Size Assertion' element
- [assert_md5hex](reference#assert_md5hex) - defines 'MD5Hex Assertion' element
- [assert_json](reference#assert_json) - defines 'JSON Assertion' element
- [assert_xpath](reference#assert_xpath) - defines 'XPath Assertion' element
- [check_request](reference#check_request) - defines simplified version of request assertions
- [check_response](reference#check_response) - defines simplified version of response assertions
- [check_size](reference#check_size) - defines a simplified version of 'Size Assertion' element
- [jsrassertion](reference#jsrassertion) - defines 'JSR223 Assertion' element

### Extractors

- [extract_css](reference#extract_css) - defines 'CSS Selector Extractor' element
- [extract_json](reference#extract_json) - defines 'JSON Extractor' element
- [extract_regex](reference#extract_regex) - defines 'Regular Expression Extractor' element

### Postprocessors

- [jsrpostprocessor](reference#jsrpostprocessor) - defines 'JSR223 PostProcessor' element

### Preprocessors

- [jsrpreprocessor](reference#jsrpreprocessor) - defines 'JSR223 PreProcessor' element

### Timers

- [timer](reference#timer) - defines 'Constant Timer' element
- [uniform](reference#uniform) - defines 'Uniform Timer' element<
- [jsrtimer](reference#jsrtimer) - defines 'JSR223 Timer' element

### Others

- [insert](reference#insert) - defines insert element for external script
- [params](reference#params) - defines parameters for 'HTTP Request' sampler
- [param](reference#param) - defines single parameter for 'HTTP Request' sampler
- [body](reference#body) - defines body for 'HTTP Request' sampler
- [arguments](reference#arguments) - defines user variables element inside a test plan
- [argument](reference#argument) - defines single user variable in arguments

