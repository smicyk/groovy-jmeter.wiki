
### Plan

- [plan](https://github.com/smicyk/groovy-jmeter/wiki/reference#plan) - defines 'Test Plan' element
  - [argument](https://github.com/smicyk/groovy-jmeter/wiki/reference#plan_argument) - defines single user variable in arguments
  - [arguments](https://github.com/smicyk/groovy-jmeter/wiki/reference#plan_arguments) - defines user variables element inside a test plan

### Group

- [after](https://github.com/smicyk/groovy-jmeter/wiki/reference#after) - defines tear down group ('TearDown Group') element
- [before](https://github.com/smicyk/groovy-jmeter/wiki/reference#before) - defines setup group ('SetUp Group') element
- [group](https://github.com/smicyk/groovy-jmeter/wiki/reference#group) - defines users group ('Thread Group') element
- [schedule](https://github.com/smicyk/groovy-jmeter/wiki/reference#schedule) - defines users group ('Open Model Thread Group') element

### Controller

- [execute](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute) - defines generic execution controller (includes 'If', 'While', 'Once Only' and others)
- [execute_if](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_if) - defines 'If' controller
- [execute_interleave](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_interleave) - defines 'Interleave' controller
- [execute_once](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_once) - defines 'Once Only' controller
- [execute_order](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_order) - defines 'Random Order' controller
- [execute_percent](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_percent) - defines 'Throughput (Percent)' controller
- [execute_random](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_random) - defines 'Random' controller
- [execute_runtime](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_runtime) - defines 'Runtime' controller
- [execute_switch](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_switch) - defines 'Switch' controller
- [execute_total](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_total) - defines 'Throughput (Total)' controller
- [execute_while](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_while) - defines 'While' controller
- [for_each](https://github.com/smicyk/groovy-jmeter/wiki/reference#for_each) - defines 'ForEach' controller
- [include](https://github.com/smicyk/groovy-jmeter/wiki/reference#include) - defines 'Include' controller
- [include_raw](https://github.com/smicyk/groovy-jmeter/wiki/reference#include_raw) - defines 'Include' controller with raw JMX content
- [loop](https://github.com/smicyk/groovy-jmeter/wiki/reference#loop) - defines 'Loop' controller
- [section](https://github.com/smicyk/groovy-jmeter/wiki/reference#section) - defines 'Critical Section' controller
- [simple](https://github.com/smicyk/groovy-jmeter/wiki/reference#simple) - defines 'Simple' controller
- [transaction](https://github.com/smicyk/groovy-jmeter/wiki/reference#transaction) - defines 'Transaction' controller

### Sampler

- [ajp](https://github.com/smicyk/groovy-jmeter/wiki/reference#ajp) - defines 'AJP Request' sampler
  - [body](https://github.com/smicyk/groovy-jmeter/wiki/reference#ajp_body) - defines body for 'AJP Request' sampler
  - [file](https://github.com/smicyk/groovy-jmeter/wiki/reference#ajp_file) - defines single file upload for 'AJP Request' sampler
  - [files](https://github.com/smicyk/groovy-jmeter/wiki/reference#ajp_files) - defines files upload for 'AJP Request' sampler
  - [param](https://github.com/smicyk/groovy-jmeter/wiki/reference#ajp_param) - defines single parameter for 'AJP Request' sampler
  - [params](https://github.com/smicyk/groovy-jmeter/wiki/reference#ajp_params) - defines parameters for 'AJP Request' sampler
  - [resources](https://github.com/smicyk/groovy-jmeter/wiki/reference#ajp_resources) - defines 'AJP Request' resources configuration
- [debug](https://github.com/smicyk/groovy-jmeter/wiki/reference#debug) - defines 'Debug' sampler
- [flow](https://github.com/smicyk/groovy-jmeter/wiki/reference#flow) - defines 'Flow Control Action' sampler
- [graphql](https://github.com/smicyk/groovy-jmeter/wiki/reference#graphql) - defines 'GraphQL HTTP Request' sampler
  - [execute](https://github.com/smicyk/groovy-jmeter/wiki/reference#graphql_execute) - defines 'GraphQL HTTP Request' execute configuration
  - [operation](https://github.com/smicyk/groovy-jmeter/wiki/reference#graphql_operation) - defines 'GraphQL HTTP Request' operation configuration
  - [proxy](https://github.com/smicyk/groovy-jmeter/wiki/reference#graphql_proxy) - defines 'GraphQL HTTP Request' proxy configuration
  - [source](https://github.com/smicyk/groovy-jmeter/wiki/reference#graphql_source) - defines 'GraphQL HTTP Request' source configuration
  - [timeout](https://github.com/smicyk/groovy-jmeter/wiki/reference#graphql_timeout) - defines 'GraphQL HTTP Request' timeout configuration
  - [variables](https://github.com/smicyk/groovy-jmeter/wiki/reference#graphql_variables) - defines 'GraphQL HTTP Request' variables configuration
- [http](https://github.com/smicyk/groovy-jmeter/wiki/reference#http) - defines 'HTTP Request' sampler
  - [body](https://github.com/smicyk/groovy-jmeter/wiki/reference#http_body) - defines body for 'HTTP Request' sampler
  - [file](https://github.com/smicyk/groovy-jmeter/wiki/reference#http_file) - defines single file upload for 'HTTP Request' sampler
  - [files](https://github.com/smicyk/groovy-jmeter/wiki/reference#http_files) - defines files upload for 'HTTP Request' sampler
  - [param](https://github.com/smicyk/groovy-jmeter/wiki/reference#http_param) - defines single parameter for 'HTTP Request' sampler
  - [params](https://github.com/smicyk/groovy-jmeter/wiki/reference#http_params) - defines parameters for 'HTTP Request' sampler
  - [proxy](https://github.com/smicyk/groovy-jmeter/wiki/reference#http_proxy) - defines 'HTTP Request' proxy configuration
  - [resources](https://github.com/smicyk/groovy-jmeter/wiki/reference#http_resources) - defines 'HTTP Request' resources configuration
  - [source](https://github.com/smicyk/groovy-jmeter/wiki/reference#http_source) - defines 'HTTP Request' source configuration
  - [timeout](https://github.com/smicyk/groovy-jmeter/wiki/reference#http_timeout) - defines 'HTTP Request' timeout configuration
- [java_request](https://github.com/smicyk/groovy-jmeter/wiki/reference#java_request) - defines 'Java Request' element
  - [argument](https://github.com/smicyk/groovy-jmeter/wiki/reference#java_request_argument) - defines single user variable in arguments
  - [arguments](https://github.com/smicyk/groovy-jmeter/wiki/reference#java_request_arguments) - defines user variables element inside a java_request listener
- [jdbc_request](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_request) - defines 'JDBC Request' sampler
- [jsrsampler](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrsampler) - defines 'JSR223' sampler

### Timer

- [constant_throughput](https://github.com/smicyk/groovy-jmeter/wiki/reference#constant_throughput) - defines 'Constant Throughput Timer' element
- [constant_timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#constant_timer) - defines 'Constant Timer' element
- [gaussian_timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#gaussian_timer) - defines 'Gaussian Random Timer' element
- [jsrtimer](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrtimer) - defines 'JSR223 Timer' element
- [poisson_timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#poisson_timer) - defines 'Poisson Random Timer' element
- [precise_throughput](https://github.com/smicyk/groovy-jmeter/wiki/reference#precise_throughput) - defines 'Precise Throughput Timer' element
- [synchronizing_timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#synchronizing_timer) - defines 'Synchronizing Timer' element
- [throughput](https://github.com/smicyk/groovy-jmeter/wiki/reference#throughput) - defines 'Throughput' element
- [timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#timer) - defines 'Timer' element
- [uniform_timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#uniform_timer) - defines 'Uniform Random Timer' element

### Extractor

- [extract_css](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_css) - defines 'CSS Selector Extractor' element
- [extract_jmes](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_jmes) - defines 'JSON JMES Extractor' element
- [extract_json](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_json) - defines 'JSON Extractor' element
- [extract_regex](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_regex) - defines 'Regular Expression Extractor' element
- [extract_xpath](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_xpath) - defines 'XPath2 Extractor' element

### Postprocessor

- [debug_postprocessor](https://github.com/smicyk/groovy-jmeter/wiki/reference#debug_postprocessor) - defines 'Debug PostProcessor' element
- [jdbc_postprocessor](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_postprocessor) - defines 'JDBC PostProcessor' element
- [jsrpostprocessor](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrpostprocessor) - defines 'JSR223 PostProcessor' element

### Preprocessor

- [jdbc_preprocessor](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_preprocessor) - defines 'JDBC PreProcessor' element
- [jsrpreprocessor](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrpreprocessor) - defines 'JSR223 PreProcessor' element

### Assertion

- [assert_duration](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_duration) - defines 'Duration Assertion' element
- [assert_jmes](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_jmes) - defines 'JSON JMES Assertion' element
- [assert_json](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_json) - defines 'JSON Assertion' element
- [assert_md5hex](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_md5hex) - defines 'MD5Hex Assertion' element
- [assert_response](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_response) - defines 'Response Assertion' element
- [assert_size](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_size) - defines 'Size Assertion' element
- [assert_xpath](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_xpath) - defines 'XPath Assertion' element
- [jsrassertion](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrassertion) - defines 'JSR223 Assertion' element

### Config

- [authorization](https://github.com/smicyk/groovy-jmeter/wiki/reference#authorization) - defines single authorization entry
- [authorizations](https://github.com/smicyk/groovy-jmeter/wiki/reference#authorizations) - defines 'Authorization' config element
- [cache](https://github.com/smicyk/groovy-jmeter/wiki/reference#cache) - defines 'HTTP Cache Manager' config element
- [cookie](https://github.com/smicyk/groovy-jmeter/wiki/reference#cookie) - defines single cookie element
- [cookies](https://github.com/smicyk/groovy-jmeter/wiki/reference#cookies) - defines 'HTTP Cookie Manager' config element
- [counter](https://github.com/smicyk/groovy-jmeter/wiki/reference#counter) - defines 'Counter' config element
- [csv](https://github.com/smicyk/groovy-jmeter/wiki/reference#csv) - defines 'CSV Data Set Config' config element
- [defaults](https://github.com/smicyk/groovy-jmeter/wiki/reference#defaults) - defines 'HTTP Request Defaults' config element
  - [body](https://github.com/smicyk/groovy-jmeter/wiki/reference#defaults_body) - defines body for 'HTTP Request Defaults' config
  - [param](https://github.com/smicyk/groovy-jmeter/wiki/reference#defaults_param) - defines single parameter for 'HTTP Request Defaults' config
  - [params](https://github.com/smicyk/groovy-jmeter/wiki/reference#defaults_params) - defines parameters for 'HTTP Request Defaults' config
  - [proxy](https://github.com/smicyk/groovy-jmeter/wiki/reference#defaults_proxy) - defines 'HTTP Request Defaults' Proxy configuration
  - [resources](https://github.com/smicyk/groovy-jmeter/wiki/reference#defaults_resources) - defines 'HTTP Request Defaults' resources configuration
  - [source](https://github.com/smicyk/groovy-jmeter/wiki/reference#defaults_source) - defines 'HTTP Request Defaults' source configuration
  - [timeout](https://github.com/smicyk/groovy-jmeter/wiki/reference#defaults_timeout) - defines 'HTTP Request Defaults' timeout configuration
- [dns](https://github.com/smicyk/groovy-jmeter/wiki/reference#dns) - defines 'DNS Cache Manager' element
  - [host](https://github.com/smicyk/groovy-jmeter/wiki/reference#dns_host) - defines static table host
- [header](https://github.com/smicyk/groovy-jmeter/wiki/reference#header) - defines single header
- [headers](https://github.com/smicyk/groovy-jmeter/wiki/reference#headers) - defines 'HTTP Header Manager' config element
- [jdbc](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc) - defines 'JDBC Config' or 'JDBC Request' element
  - [autocommit](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_autocommit) - defines autocommit 'JDBC Request' sampler
  - [callable](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_callable) - defines query properties part of 'JDBC Request' sampler (callable type)
  - [commit](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_commit) - defines commit 'JDBC Request' sampler
  - [connection](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_connection) - defines 'JDBC Connection' element
  - [execute](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_execute) - defines query properties part of 'JDBC Request' sampler (update and prepared update type)
  - [init](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_init) - defines 'JDBC Init' element
  - [param](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_param) - defines JDBC Query paratemter
  - [params](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_params) - defines JDBC Query parameters
  - [pool](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_pool) - defines 'JDBC Pool' element
  - [query](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_query) - defines query properties part of 'JDBC Request' sampler (select and prepared update
  - [rollback](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_rollback) - defines rollback 'JDBC Request' sampler
  - [validation](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_validation) - defines 'JDBC Validation' element
- [jdbc_config](https://github.com/smicyk/groovy-jmeter/wiki/reference#jdbc_config) - defines 'JDBC Connection Configuration' element
- [login](https://github.com/smicyk/groovy-jmeter/wiki/reference#login) - defines 'Login Config Element' config element
- [random](https://github.com/smicyk/groovy-jmeter/wiki/reference#random) - defines 'Random Variable' config element
- [variable](https://github.com/smicyk/groovy-jmeter/wiki/reference#variable) - defines single user variable
- [variables](https://github.com/smicyk/groovy-jmeter/wiki/reference#variables) - defines 'User Defined Variables' config element

### Listener

- [aggregate](https://github.com/smicyk/groovy-jmeter/wiki/reference#aggregate) - defines 'Aggregate Report' element
- [backend](https://github.com/smicyk/groovy-jmeter/wiki/reference#backend) - defines 'Backend Listener' element
  - [argument](https://github.com/smicyk/groovy-jmeter/wiki/reference#backend_argument) - defines single user variable in arguments
  - [arguments](https://github.com/smicyk/groovy-jmeter/wiki/reference#backend_arguments) - defines user variables element inside a backend listener
- [jsrlistener](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrlistener) - defines 'JSR223 Listener' element
- [summary](https://github.com/smicyk/groovy-jmeter/wiki/reference#summary) - defines 'Summary Report' element
- [view](https://github.com/smicyk/groovy-jmeter/wiki/reference#view) - defines 'View Results Tree' element

### Check

- [check_request](https://github.com/smicyk/groovy-jmeter/wiki/reference#check_request) - defines simplified version of request assertions
- [check_response](https://github.com/smicyk/groovy-jmeter/wiki/reference#check_response) - defines simplified version of response assertions
- [check_size](https://github.com/smicyk/groovy-jmeter/wiki/reference#check_size) - defines simplified version of 'Size Assertion' element

### Other

- [insert](https://github.com/smicyk/groovy-jmeter/wiki/reference#insert) - defines insert element for external groovy script
