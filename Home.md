### Plan

- [plan](https://github.com/smicyk/groovy-jmeter/wiki/reference#plan---defines-test-plan-element) - defines 'Test Plan' element 

### Group

- [group](https://github.com/smicyk/groovy-jmeter/wiki/reference#group---defines-users-group-thread-group-element) - defines users group ('Thread Group') element
- [before](https://github.com/smicyk/groovy-jmeter/wiki/reference#before---defines-setup-group-setup-group-element) - defines setup group ('SetUp Group') element
- [after](https://github.com/smicyk/groovy-jmeter/wiki/reference#after---defines-tear-down-group-teardown-group-element) - defines tear down group ('TearDown Group') element

### Samplers

- [http](https://github.com/smicyk/groovy-jmeter/wiki/reference#http---defines-http-request-sampler) - defines 'HTTP Request' sampler
- [ajp](https://github.com/smicyk/groovy-jmeter/wiki/reference#ajp---defines-ajp-request-sampler) - defines 'AJP Request' sampler
- [debug](https://github.com/smicyk/groovy-jmeter/wiki/reference#debug---defines-debug-sampler) - defines 'Debug' sampler
- [flow](https://github.com/smicyk/groovy-jmeter/wiki/reference#flow---defines-flow-control-action-sampler) - defines 'Flow Control Action' sampler
- [jsrsampler](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrsampler---defines-jsr223-sampler) - defines 'JSR223' sampler

### Config

- [authorizations](https://github.com/smicyk/groovy-jmeter/wiki/reference#authorizations---defines-authorization-config-element) - defines 'Authorization' config element
- [authorization](https://github.com/smicyk/groovy-jmeter/wiki/reference#authorization---defines-single-authorization-entry) - defines single authorization entry
- [variables](https://github.com/smicyk/groovy-jmeter/wiki/reference#variables---defines-user-defined-variables-config-element) - defines 'User Defined Variables' config element
- [variable](https://github.com/smicyk/groovy-jmeter/wiki/reference#variable---defines-single-user-variable) - defines single user variable
- [cache](https://github.com/smicyk/groovy-jmeter/wiki/reference#cache---defines-http-cache-manager-config-element) - defines 'HTTP Cache Manager' config element
- [cookies](https://github.com/smicyk/groovy-jmeter/wiki/reference#cookies---defines-http-cookie-manager-config-element) - defines 'HTTP Cookie Manager' config element
- [cookie](https://github.com/smicyk/groovy-jmeter/wiki/reference#cookie---defines-single-cookie-element) - defines single cookie element
- [login](https://github.com/smicyk/groovy-jmeter/wiki/reference#login---defines-login-config-element-config-element) - defines 'Login Config Element' config element
- [csv](https://github.com/smicyk/groovy-jmeter/wiki/reference#csv---defines-csv-data-set-config-config-element) - defines 'CSV Data Set Config' config element
- [random](https://github.com/smicyk/groovy-jmeter/wiki/reference#random---defines-random-variable-config-element) - defines 'Random Variable' config element
- [counter](https://github.com/smicyk/groovy-jmeter/wiki/reference#counter---defines-counter-config-element) - defines 'Counter' config element
- [headers](https://github.com/smicyk/groovy-jmeter/wiki/reference#headers---defines-http-header-manager-config-element) - defines 'HTTP Header Manager' config element
- [header](https://github.com/smicyk/groovy-jmeter/wiki/reference#header---defines-single-header) - defines single header
- [defaults](https://github.com/smicyk/groovy-jmeter/wiki/reference#defaults---defines-http-request-defaults-config-element) - defines 'HTTP Request Defaults' config element

### Controllers

- [loop](https://github.com/smicyk/groovy-jmeter/wiki/reference#loop---defines-loop-controller) - defines 'Loop' controller
- [for_each](https://github.com/smicyk/groovy-jmeter/wiki/reference#for_each---defines-foreach-controller) - defines 'ForEach' controller
- [execute](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute---defines-generic-execution-controller-includes-if-while-once-only-and-others) - defines generic execution controller (includes 'If', 'While', 'Once Only' and others)
- [execute_order](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_order---defines-random-order-controller) - defines 'Random Order' controller
- [execute_switch](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_switch---defines-switch-controller) - defines 'Switch' controller
- [execute_percent](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_percent---defines-throughput-percent-controller) - defines 'Throughput (Percent)' controller
- [execute_total](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_total---defines-throughput-total-controller) - defines 'Throughput (Total)' controller
- [execute_while](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_while---defines-while-controller) - defines 'While' controller
- [execute_if](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_if---defines-if-controller) - defines 'If' controller
- [execute_once](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_once---defines-once-only-controller) - defines 'Once Only' controller
- [execute_runtime](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_runtime---defines-runtime-controller) - defines 'Runtime' controller
- [execute_interleave](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_interleave---defines-interleave-controller) - defines 'Interleave' controller
- [execute_random](https://github.com/smicyk/groovy-jmeter/wiki/reference#execute_random---defines-random-controller) - defines 'Random' controller
- [include](https://github.com/smicyk/groovy-jmeter/wiki/reference#include---defines-include-controller) - defines 'Include' controller
- [section](https://github.com/smicyk/groovy-jmeter/wiki/reference#section---defines-critical-section-controller) - defines 'Critical Section' controller
- [simple](https://github.com/smicyk/groovy-jmeter/wiki/reference#simple---defines-simple-controller) - defines 'Simple' controller
- [transaction](https://github.com/smicyk/groovy-jmeter/wiki/reference#transaction---defines-transaction-controller) - defines 'Transaction' controller

### Listeners

- [backend](https://github.com/smicyk/groovy-jmeter/wiki/reference#backend---defines-backend-listener-element) - defines 'Backend Listener' element
- [aggregate](https://github.com/smicyk/groovy-jmeter/wiki/reference#aggregate---defines-aggregate-report-element) - defines 'Aggregate Report' element
- [summary](https://github.com/smicyk/groovy-jmeter/wiki/reference#summary---defines-summary-report-element) - defines 'Summary Report' element
- [jsrlistener](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrlistener---defines-jsr223-listener-element) - defines 'JSR223 Listener' element

### Assertions

- [assert_response](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_response---defines-response-assertion-element) - defines 'Response Assertion' element
- [assert_duration](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_duration---defines-duration-assertion-element) - defines 'Duration Assertion' element
- [assert_size](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_size---defines-size-assertion-element) - defines 'Size Assertion' element
- [assert_md5hex](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_md5hex---defines-md5hex-assertion-element) - defines 'MD5Hex Assertion' element
- [assert_json](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_json---defines-json-assertion-element) - defines 'JSON Assertion' element
- [assert_xpath](https://github.com/smicyk/groovy-jmeter/wiki/reference#assert_xpath---defines-xpath-assertion-element) - defines 'XPath Assertion' element
- [check_request](https://github.com/smicyk/groovy-jmeter/wiki/reference#check_request---defines-simplified-version-of-request-assertions) - defines simplified version of request assertions
- [check_response](https://github.com/smicyk/groovy-jmeter/wiki/reference#check_response---defines-simplified-version-of-response-assertions) - defines simplified version of response assertions
- [check_size](https://github.com/smicyk/groovy-jmeter/wiki/reference#check_size---defines-simplified-version-of-size-assertion-element) - defines a simplified version of 'Size Assertion' element
- [jsrassertion](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrassertion---defines-jsr223-assertion-element) - defines 'JSR223 Assertion' element

### Extractors

- [extract_css](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_css---defines-css-selector-extractor-element) - defines 'CSS Selector Extractor' element
- [extract_json](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_json---defines-json-extractor-element) - defines 'JSON Extractor' element
- [extract_regex](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_regex---defines-regular-expression-extractor-element) - defines 'Regular Expression Extractor' element
- [extract_xpath](https://github.com/smicyk/groovy-jmeter/wiki/reference#extract_xpath---defines-xpath2-extractor-element) - defines 'XPath2 Extractor' element

### Postprocessors

- [jsrpostprocessor](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrpostprocessor---defines-jsr223-postprocessor-element) - defines 'JSR223 PostProcessor' element

### Preprocessors

- [jsrpreprocessor](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrpreprocessor---defines-jsr223-preprocessor-element) - defines 'JSR223 PreProcessor' element

### Timers

- [timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#timer---defines-timer-element) - defines 'Timer' element
- [constant_timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#constant_timer---defines-constant-timer-element) - defines 'Constant Timer' element
- [uniform_timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#uniform_timer---defines-uniform-timer-element) - defines 'Uniform Timer' element<
- [poisson_timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#poisson_timer---defines-poisson-random-timer-element) - defines 'Poisson Random Timer' element
- [gaussian_timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#gaussian_timer---defines-gaussian-random-timer-element) - defines 'Gaussian Random Timer' element
- [throughput](https://github.com/smicyk/groovy-jmeter/wiki/reference#throughput---defines-throughput-element) - defines 'Throughput' element
- [constant_throughput](https://github.com/smicyk/groovy-jmeter/wiki/reference#constant_throughput---defines-constant-throughput-timer-element) - defines 'Constant Throughput Timer' element
- [precise_throughput](https://github.com/smicyk/groovy-jmeter/wiki/reference#precise_throughput---defines-precise-throughput-timer-element) - defines 'Precise Throughput Timer' element
- [synchronizing_timer](https://github.com/smicyk/groovy-jmeter/wiki/reference#synchronizing_timer---defines-synchronizing-timer-element) - defines 'Synchronizing Timer' element
- [jsrtimer](https://github.com/smicyk/groovy-jmeter/wiki/reference#jsrtimer---defines-jsr223-timer-element) - defines 'JSR223 Timer' element

### Others

- [insert](https://github.com/smicyk/groovy-jmeter/wiki/reference#insert---defines-insert-element-for-external-script) - defines insert element for external script
- [params](https://github.com/smicyk/groovy-jmeter/wiki/reference#params---defines-parameters-for-http-request-sampler) - defines parameters for 'HTTP Request' sampler
- [param](https://github.com/smicyk/groovy-jmeter/wiki/reference#param---defines-single-parameter-for-http-request-sampler) - defines single parameter for 'HTTP Request' sampler
- [body](https://github.com/smicyk/groovy-jmeter/wiki/reference#body---defines-body-for-http-request-sampler) - defines body for 'HTTP Request' sampler
- [arguments](https://github.com/smicyk/groovy-jmeter/wiki/reference#arguments---defines-user-variables-element-inside-a-test-plan) - defines user variables element inside a test plan
- [argument](https://github.com/smicyk/groovy-jmeter/wiki/reference#argument---defines-single-user-variable-in-arguments) - defines single user variable in arguments
- [file](https://github.com/smicyk/groovy-jmeter/wiki/reference#file---defines-single-file-upload-for-http-request-sampler) - defines single file upload for 'HTTP Request' sampler
- [files](https://github.com/smicyk/groovy-jmeter/wiki/reference#files---defines-files-upload-for-http-request-sampler) - Defines files upload for 'HTTP Request' sampler
