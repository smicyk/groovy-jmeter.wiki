#### [after](#after)
Defines tear down group ('TearDown Group') element
```groovy
after (
    name: string
    comments: string
    enabled: boolean (true)
    users: integer (1)                                [1..9223372036854775807]
    rampUp: integer (1)                               [1..9223372036854775807]
    keepUser: boolean (true)
    scheduler: boolean
    delay: integer                                    [0..9223372036854775807]
    duration: integer                                 [0..9223372036854775807]
    loops: integer (1)                                [1..9223372036854775807]
    forever: boolean
    onError: string ('continue')                      [continue, start_next, stop_user, stop_test, stop_now]
) {
}
```
#### [aggregate](#aggregate)
Defines 'Aggregate Report' element
```groovy
aggregate (
    name: string                                      
    comments: string
    enabled: boolean
    file: string                                      
    errorsOnly: boolean                               
    successesOnly: boolean                            
    assertions: boolean                               
    bytes: boolean                                    
    code: boolean                                     
    connectTime: boolean                              
    dataType: boolean                                 
    encoding: boolean                                 
    fieldNames: boolean                               
    fileName: boolean                                 
    hostname: boolean                                 
    idleTime: boolean                                 
    label: boolean                                    
    latency: boolean                                  
    message: boolean                                  
    requestHeaders: boolean                           
    responseData: boolean                             
    responseHeaders: boolean                          
    sampleCount: boolean                              
    samplerData: boolean                              
    sentBytes: boolean                                
    subresults: boolean                               
    success: boolean                                  
    threadCounts: boolean                             
    threadName: boolean                               
    time: boolean                                     
    timestamp: boolean                                
    url: boolean                                      
    xml: boolean
) {
}
```
#### [ajp](#ajp)
Defines 'AJP Request' sampler
```groovy
ajp (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    method: string                                    
    protocol: string                                  
    domain: string                                    
    port: integer                                     [1..65535]
    path: string                                      
    encoding: string                                  
    autoRedirects: boolean                            
    followRedirects: boolean (true)                   
    keepAlive: boolean (true)                         
    multipart: boolean                                
    browserCompatibleMultipart: boolean               
    saveAsMD5: boolean                                
) {
}
```
#### [body](#ajp_body)
Defines body for 'AJP Request' sampler
```groovy
body (
    file: string                                      
    inline: string                                    
    encoding: string ('UTF-8')                        
) {
}
```
#### [file](#ajp_file)
Defines single file upload for 'AJP Request' sampler
```groovy
file (
    file: string                                      
    name: object                                      
    type: boolean                                     
) {
}
```
#### [files](#ajp_files)
Defines files upload for 'AJP Request' sampler
```groovy
files (
) {
}
```
#### [param](#ajp_param)
Defines single parameter for 'AJP Request' sampler
```groovy
param (
    name: string                                      
    value: object                                     
    encoded: boolean                                  
    encoding: string ('UTF-8')                        
) {
}
```
#### [params](#ajp_params)
Defines parameters for 'AJP Request' sampler
```groovy
params (
    values: map                                       
) {
}
```
#### [resources](#ajp_resources)
Defines 'AJP Request' resources configuration
```groovy
resources (
    parallel: integer (6)                             
    urlInclude: string                                
    urlExclude: string                                
) {
}
```
#### [assert_duration](#assert_duration)
Defines 'Duration Assertion' element
```groovy
assert_duration (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    applyTo: string ('all')                           [all, parent, children, variable]
    duration: long                                    [0..9223372036854775807]
) {
}
```
#### [assert_jmes](#assert_jmes)
Defines 'JSON JMES Assertion' element
```groovy
assert_jmes (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    expression: string ('$.')                         
    assertValue: boolean                              
    assertAsRegex: boolean (true)                     
    value: string                                     
    expectNull: boolean                               
    invert: boolean                                   
) {
}
```
#### [assert_json](#assert_json)
Defines 'JSON Assertion' element
```groovy
assert_json (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    expression: string ('$.')                         
    assertValue: boolean                              
    assertAsRegex: boolean (true)                     
    value: string                                     
    expectNull: boolean                               
    invert: boolean                                   
) {
}
```
#### [assert_md5hex](#assert_md5hex)
Defines 'MD5Hex Assertion' element
```groovy
assert_md5hex (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    value: string                                     
) {
}
```
#### [assert_response](#assert_response)
Defines 'Response Assertion' element
```groovy
assert_response (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    applyTo: string ('all')                           [all, parent, children, variable]
    variable: string                                  
    field: string ('response_data')                   [response_data, response_document, response_code, response_message, response_headers, request_data, request_headers, url]
    message: string                                   
    rule: string ('contains')                         [contains, matches, equals, substring]
    ignoreStatus: boolean                             
    any: boolean                                      
    negate: boolean                                   
) {
}
```
#### [assert_size](#assert_size)
Defines 'Size Assertion' element
```groovy
assert_size (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    applyTo: string ('all')                           [all, parent, children, variable]
    variable: string                                  
    field: string ('response_data')                   [response_data, response_body, response_code, response_message, response_headers]
    rule: string ('eq')                               [contains, matches, equals, substring]
    size: long                                        [0..9223372036854775807]
) {
}
```
#### [assert_xpath](#assert_xpath)
Defines 'XPath Assertion' element
```groovy
assert_xpath (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    applyTo: string ('all')                           [all, parent, children, variable]
    variable: string                                  
    expression: string ('/')                          
    ignoreWhitespace: boolean                         
    validate: boolean                                 
    useNamespace: boolean                             
    fetchDtd: boolean                                 
    failOnNoMatch: boolean                            
    useTolerant: boolean                              
    reportErrors: boolean                             
    showWarnings: boolean                             
    quiet: boolean (true)                             
) {
}
```
#### [authorization](#authorization)
Defines single authorization entry
```groovy
authorization (
    url: string                                       
    username: string                                  
    password: string                                  
    domain: string                                    
    realm: string                                     
    mechanism: string ('BASIC')                       [BASIC, DIGEST, KERBEROS, BASIC_DIGEST]
) {
}
```
#### [authorizations](#authorizations)
Defines 'Authorization' config element
```groovy
authorizations (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    clearEachIteration: boolean                       
    useUserConfig: boolean                            
) {
}
```
#### [backend](#backend)
Defines 'Backend Listener' element
```groovy
backend (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    classname: string ('org.apache.jmeter.visualizers.backend.influxdb.InfluxdbBackendListenerClient')
    queueSize: integer (5000)                         [1..9223372036854775807]
) {
}
```
#### [argument](#backend_argument)
Defines single user variable in arguments
```groovy
argument (
    name: string                                      
    value: string                                     
) {
}
```
#### [arguments](#backend_arguments)
Defines user variables element inside a backend listener
```groovy
arguments (
    values: map                                       
) {
}
```
#### [before](#before)
Defines setup group ('SetUp Group') element
```groovy
before (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    users: integer (1)                                [1..9223372036854775807]
    rampUp: integer (1)                               [1..9223372036854775807]
    keepUser: boolean (true)                          
    scheduler: boolean                                
    delay: integer                                    [0..9223372036854775807]
    duration: integer                                 [0..9223372036854775807]
    loops: integer (1)                                [1..9223372036854775807]
    forever: boolean                                  
    onError: string ('continue')                      [continue, start_next, stop_user, stop_test, stop_now]
) {
}
```
#### [cache](#cache)
Defines 'HTTP Cache Manager' config element
```groovy
cache (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    clearEachIteration: boolean                       
    useExpires: boolean (true)                        
    maxSize: integer (5000)                           [0..9223372036854775807]
    useUserConfig: boolean                            
) {
}
```
#### [check_request](#check_request)
Defines simplified version of request assertions
```groovy
check_request (
    applyTo: string ('all')                           [all, parent, children, variable]
) {
}
```
#### [check_response](#check_response)
Defines simplified version of response assertions
```groovy
check_response (
    applyTo: string ('all')                           [all, parent, children, variable]
) {
}
```
#### [check_size](#check_size)
Defines simplified version of 'Size Assertion' element
```groovy
check_size (
    applyTo: string ('all')                           [all, parent, children, variable]
) {
}
```
#### [constant_throughput](#constant_throughput)
Defines 'Constant Throughput Timer' element
```groovy
constant_throughput (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    target: double                                    [0..9223372036854775807]
    basedOn: string ('user')                          [user, all_users, all_users_shared, all_users_in_group, all_users_in_group_shared]
) {
}
```
#### [constant_timer](#constant_timer)
Defines 'Constant Timer' element
```groovy
constant_timer (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    delay: long (300)                                 [0..9223372036854775807]
) {
}
```
#### [cookie](#cookie)
Defines single cookie element
```groovy
cookie (
    secure: boolean                                   
    path: string                                      
    domain: string                                    
    name: string                                      
    value: string                                     
    expires: integer                                  [0..9223372036854775807]
) {
}
```
#### [cookies](#cookies)
Defines 'HTTP Cookie Manager' config element
```groovy
cookies (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    clearEachIteration: boolean                       
    policy: string ('standard')                       [standard, compatibility, netscape, standard-strict, best-match, rfc2109, rfc2965, default, ignoreCookies]
    useUserConfig: boolean                            
) {
}
```
#### [counter](#counter)
Defines 'Counter' config element
```groovy
counter (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    perUser: boolean                                  
    reset: boolean                                    
    start: integer                                    
    end: integer (2147483647)                         
    increment: integer (1)                            
    variable: string ('c')                            
    format: string                                    
) {
}
```
#### [extract_css](#extract_css)
Defines 'CSS Selector Extractor' element
```groovy
extract_css (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    applyTo: string ('parent')                        [parent, all, children, variable]
    useEmptyValue: boolean                            
    defaultValue: string                              
    match: integer                                    [0..9223372036854775807]
    variable: string                                  
    expression: string                                
    attribute: string                                 
    engine: string ('JSOUP')                          [JSOUP, JODD]
) {
}
```
#### [csv](#csv)
Defines 'CSV Data Set Config' config element
```groovy
csv (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    ignoreFirstLine: boolean                          
    allowQuotedData: boolean                          
    recycle: boolean (true)                           
    stopUser: boolean                                 
    variables: string                                 
    file: string                                      
    encoding: string ('UTF-8')                        
    delimiter: string (',')                           
    shareMode: string ('all')                         [all, group, thread]
) {
}
```
#### [debug](#debug)
Defines 'Debug' sampler
```groovy
debug (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    displayJMeterProperties: boolean                  
    displayJMeterVariables: boolean                   
    displaySystemProperties: boolean                  
) {
}
```
#### [defaults](#defaults)
Defines 'HTTP Request Defaults' config element
```groovy
defaults (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    protocol: string ('http')                         
    domain: string                                    
    port: integer (80)                                
    method: string ('GET')                            
    path: string                                      
    encoding: string                                  
    impl: string                                      
    saveAsMD5: boolean                                
) {
}
```
#### [body](#defaults_body)
Defines body for 'HTTP Request Defaults' config
```groovy
body (
    file: string                                      
    inline: string                                    
    encoding: string ('UTF-8')                        
) {
}
```
#### [param](#defaults_param)
Defines single parameter for 'HTTP Request Defaults' config
```groovy
param (
    name: string                                      
    value: object                                     
    encoded: boolean                                  
    encoding: string ('UTF-8')                        
) {
}
```
#### [params](#defaults_params)
Defines parameters for 'HTTP Request Defaults' config
```groovy
params (
    values: map                                       
) {
}
```
#### [proxy](#defaults_proxy)
Defines 'HTTP Request Defaults' Proxy configuration
```groovy
proxy (
    scheme: string                                    
    host: string                                      
    port: string                                      
    username: string                                  
    password: string                                  
) {
}
```
#### [resources](#defaults_resources)
Defines 'HTTP Request Defaults' resources configuration
```groovy
resources (
    parallel: integer (6)                             
    urlInclude: string                                
    urlExclude: string                                
) {
}
```
#### [source](#defaults_source)
Defines 'HTTP Request Defaults' source configuration
```groovy
source (
    type: string                                      
    address: string                                   
) {
}
```
#### [timeout](#defaults_timeout)
Defines 'HTTP Request Defaults' timeout configuration
```groovy
timeout (
    connect: integer                                  [1..9223372036854775807]
    response: integer                                 [1..9223372036854775807]
) {
}
```
#### [dns](#dns)
Defines 'DNS Cache Manager' element
```groovy
dns (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    clearEachIteration: boolean                       
    useSystem: boolean (true)                         
    servers: string                                   
    values: map                                       
) {
}
```
#### [host](#host)
Defines static table host
```groovy
host (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    name: string                                      
    address: string                                   
) {
}
```
#### [execute](#execute)
Defines generic execution controller (includes 'If', 'While', 'Once Only' and others)
```groovy
execute (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    type: string                                      [if, while, once, interleave, random, order, percent, total, runtime, switch]
) {
}
```
#### [execute_if](#execute_if)
Defines 'If' controller
```groovy
execute_if (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    condition: string                                 
    useExpression: boolean (true)                     
    evaluateAll: boolean                              
) {
}
```
#### [execute_interleave](#execute_interleave)
Defines 'Interleave' controller
```groovy
execute_interleave (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    ignore: boolean                                   
    acrossUsers: boolean                              
) {
}
```
#### [execute_once](#execute_once)
Defines 'Once Only' controller
```groovy
execute_once (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
) {
}
```
#### [execute_order](#execute_order)
Defines 'Random Order' controller
```groovy
execute_order (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
) {
}
```
#### [execute_percent](#execute_percent)
Defines 'Throughput (Percent)' controller
```groovy
execute_percent (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    percent: integer (100)                            [0..100]
    perUser: boolean                                  
) {
}
```
#### [execute_random](#execute_random)
Defines 'Random' controller
```groovy
execute_random (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    ignore: boolean                                   
) {
}
```
#### [execute_runtime](#execute_runtime)
Defines 'Runtime' controller
```groovy
execute_runtime (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    runtime: integer (1)                              [0..9223372036854775807]
) {
}
```
#### [execute_switch](#execute_switch)
Defines 'Switch' controller
```groovy
execute_switch (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    value: string ('0')                               
) {
}
```
#### [execute_total](#execute_total)
Defines 'Throughput (Total)' controller
```groovy
execute_total (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    total: integer (1)                                [0..9223372036854775807]
    perUser: boolean                                  
) {
}
```
#### [execute_while](#execute_while)
Defines 'While' controller
```groovy
execute_while (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    condition: string                                 
) {
}
```
#### [flow](#flow)
Defines 'Flow Control Action' sampler
```groovy
flow (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    action: string ('pause')                          [pause, stop, stop_now, restart_next_loop, start_next, break]
    target: string ('current')                        [current, all]
    duration: integer ('0')                           [0..9223372036854775807]
) {
}
```
#### [for_each](#for_each)
Defines 'ForEach' controller
```groovy
for_each (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    in: string                                        
    out: string                                       
    separator: boolean (true)                         
    start: integer                                    
    end: integer (1)                                  
) {
}
```
#### [gaussian_timer](#gaussian_timer)
Defines 'Gaussian Random Timer' element
```groovy
gaussian_timer (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    delay: long (100)                                 [0..9223372036854775807]
    range: double (300.0)                             [0..9223372036854775807]
) {
}
```
#### [graphql](#graphql)
Defines 'GraphQL HTTP Request' sampler
```groovy
graphql (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    method: string ('POST')                           [POST, GET]
    protocol: string                                  
    domain: string                                    
    port: integer                                     [1..65535]
    path: string                                      
    encoding: string                                  
    autoRedirects: boolean                            
    followRedirects: boolean                          
    keepAlive: boolean (true)                         
    impl: string                                      [java, http]
    saveAsMD5: boolean                                
) {
}
```
#### [execute](#graphql_execute)
Defines 'GraphQL HTTP Request' execute configuration
```groovy
execute (
    inline: string                                    
    file: string                                      
) {
}
```
#### [operation](#graphql_operation)
Defines 'GraphQL HTTP Request' operation configuration
```groovy
operation (
    name: string                                      
) {
}
```
#### [proxy](#graphql_proxy)
Defines 'GraphQL HTTP Request' proxy configuration
```groovy
proxy (
    scheme: string                                    
    host: string                                      
    port: string                                      
    username: string                                  
    password: string                                  
) {
}
```
#### [source](#graphql_source)
Defines 'GraphQL HTTP Request' source configuration
```groovy
source (
    type: string                                      
    address: string                                   
) {
}
```
#### [timeout](#graphql_timeout)
Defines 'GraphQL HTTP Request' timeout configuration
```groovy
timeout (
    connect: integer                                  [1..9223372036854775807]
    response: integer                                 [1..9223372036854775807]
) {
}
```
#### [variables](#graphql_variables)
Defines 'GraphQL HTTP Request' variables configuration
```groovy
variables (
    inline: string                                    
    file: string                                      
) {
}
```
#### [group](#group)
Defines users group ('Thread Group') element
```groovy
group (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    users: integer (1)                                [1..9223372036854775807]
    rampUp: integer (1)                               [1..9223372036854775807]
    delayedStart: boolean                             
    keepUser: boolean (true)                          
    scheduler: boolean                                
    delay: integer                                    [0..9223372036854775807]
    duration: integer                                 [0..9223372036854775807]
    loops: integer (1)                                [1..9223372036854775807]
    forever: boolean                                  
    onError: string ('continue')                      [continue, start_next, stop_user, stop_test, stop_now]
) {
}
```
#### [header](#header)
Defines single header
```groovy
header (
    name: string                                      
    value: string                                     
) {
}
```
#### [headers](#headers)
Defines 'HTTP Header Manager' config element
```groovy
headers (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    values: map                                       
) {
}
```
#### [http](#http)
Defines 'HTTP Request' sampler
```groovy
http (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    method: string                                    
    protocol: string                                  
    domain: string                                    
    port: integer                                     [1..65535]
    path: string                                      
    encoding: string                                  
    autoRedirects: boolean                            
    followRedirects: boolean (true)                   
    keepAlive: boolean (true)                         
    multipart: boolean                                
    browserCompatibleMultipart: boolean               
    impl: string                                      [java, http]
    saveAsMD5: boolean                                
) {
}
```
#### [body](#http_body)
Defines body for 'HTTP Request' sampler
```groovy
body (
    file: string                                      
    inline: string                                    
    encoding: string ('UTF-8')                        
) {
}
```
#### [file](#http_file)
Defines single file upload for 'HTTP Request' sampler
```groovy
file (
    file: string                                      
    name: object                                      
    type: boolean                                     
) {
}
```
#### [files](#http_files)
Defines files upload for 'HTTP Request' sampler
```groovy
files (
) {
}
```
#### [param](#http_param)
Defines single parameter for 'HTTP Request' sampler
```groovy
param (
    name: string                                      
    value: object                                     
    encoded: boolean                                  
    encoding: string ('UTF-8')                        
) {
}
```
#### [params](#http_params)
Defines parameters for 'HTTP Request' sampler
```groovy
params (
    values: map                                       
) {
}
```
#### [proxy](#http_proxy)
Defines 'HTTP Request' proxy configuration
```groovy
proxy (
    scheme: string                                    
    host: string                                      
    port: string                                      
    username: string                                  
    password: string                                  
) {
}
```
#### [resources](#http_resources)
Defines 'HTTP Request' resources configuration
```groovy
resources (
    parallel: integer (6)                             
    urlInclude: string                                
    urlExclude: string                                
) {
}
```
#### [source](#http_source)
Defines 'HTTP Request' source configuration
```groovy
source (
    type: string                                      
    address: string                                   
) {
}
```
#### [timeout](#http_timeout)
Defines 'HTTP Request' timeout configuration
```groovy
timeout (
    connect: integer                                  [1..9223372036854775807]
    response: integer                                 [1..9223372036854775807]
) {
}
```
#### [include](#include)
Defines 'Include' controller
```groovy
include (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    file: string                                      
) {
}
```
#### [insert](#insert)
Defines insert element for external script
```groovy
insert (
    file: string                                      
) {
}
```
#### [jdbc](#jdbc)
Defines 'JDBC Config' or 'JDBC Request' element
```groovy
jdbc (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    datasource: string                                
    use: string                                       
) {
}
```
#### [autocommit](#jdbc_autocommit)
Defines autocommit 'JDBC Request' sampler
```groovy
autocommit (
    value: boolean (true)                             
) {
}
```
#### [callable](#jdbc_callable)
Defines query properties part of 'JDBC Request' sampler (callable type)
```groovy
callable (
    limit: long                                       [0..9223372036854775807]
    timeout: long                                     [0..9223372036854775807]
    result: string                                    
    variables: list                                   
    file: string                                      
    inline: string                                    
) {
}
```
#### [commit](#jdbc_commit)
Defines commit 'JDBC Request' sampler
```groovy
commit (
) {
}
```
#### [jdbc_config](#jdbc_config)
Defines 'JDBC Config' element
```groovy
jdbc_config (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    datasource: string                                
) {
}
```
#### [connection](#jdbc_connection)
Defines 'JDBC Connection' element
```groovy
connection (
    url: string                                       
    driver: string                                    
    username: string                                  
    password: string                                  
    properties: map                                   
) {
}
```
#### [execute](#jdbc_execute)
Defines query properties part of 'JDBC Request' sampler (update and prepared update type)
```groovy
execute (
    prepared: boolean (true)                          
    limit: long                                       [0..9223372036854775807]
    timeout: long                                     [0..9223372036854775807]
    result: string                                    
    variables: list                                   
    file: string                                      
    inline: string                                    
) {
}
```
#### [init](#jdbc_init)
Defines 'JDBC Init' element
```groovy
init (
    inline: list                                      
    file: string                                      
) {
}
```
#### [param](#jdbc_param)
Defines JDBC Query paratemter
```groovy
param (
    value: object                                     
    type: string                                      
) {
}
```
#### [params](#jdbc_params)
Defines JDBC Query parameters
```groovy
params (
) {
}
```
#### [pool](#jdbc_pool)
Defines 'JDBC Pool' element
```groovy
pool (
    connections: long                                 
    wait: long (10000)                                
    eviction: long (60000)                            
    autocommit: boolean (true)                        
    isolation: string ('DEFAULT')                     [DEFAULT, TRANSACTION_NONE, TRANSACTION_READ_UNCOMMITTED, TRANSACTION_READ_UNCOMMITTED, TRANSACTION_SERIALIZABLE, TRANSACTION_REPEATABLE_READ]
    preinit: boolean                                  
) {
}
```
#### [jdbc_postprocessor](#jdbc_postprocessor)
Defines 'JDBC PostProcessor' element
```groovy
jdbc_postprocessor (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    use: string                                       
) {
}
```
#### [jdbc_preprocessor](#jdbc_preprocessor)
Defines 'JDBC PreProcessor' element
```groovy
jdbc_preprocessor (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    use: string                                       
) {
}
```
#### [query](#jdbc_query)
Defines query properties part of 'JDBC Request' sampler (select and prepared update
```groovy
query (
    prepared: boolean (true)                          
    limit: long                                       [0..9223372036854775807]
    timeout: long                                     [0..9223372036854775807]
    result: string                                    
    variables: list                                   
    file: string                                      
    inline: string                                    
) {
}
```
#### [jdbc_request](#jdbc_request)
Defines 'JDBC Request' sampler
```groovy
jdbc_request (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    use: string                                       
) {
}
```
#### [rollback](#jdbc_rollback)
Defines rollback 'JDBC Request' sampler
```groovy
rollback (
) {
}
```
#### [validation](#jdbc_validation)
Defines 'JDBC Validation' element
```groovy
validation (
    idle: boolean (true)                              
    timeout: long (5000)                              
    query: string                                     
) {
}
```
#### [extract_jmes](#extract_jmes)
Defines 'JSON JMES Extractor' element
```groovy
extract_jmes (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    applyTo: string ('parent')                        [parent, all, children, variable]
    defaultValue: string                              
    match: integer (1)                                [1..9223372036854775807]
    variable: string                                  
    expression: string                                
) {
}
```
#### [extract_json](#extract_json)
Defines 'JSON Extractor' element
```groovy
extract_json (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    applyTo: string ('parent')                        [parent, all, children, variable]
    defaultValues: string                             
    matches: integer ([1])                            [1..9223372036854775807]
    variables: string                                 
    expressions: string                               
    concatenation: boolean                            
) {
}
```
#### [jsrassertion](#jsrassertion)
Defines 'JSR223 Assertion' element
```groovy
jsrassertion (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
    language: string ('groovy')                       [groovy]
) {
}
```
#### [jsrlistener](#jsrlistener)
Defines 'JSR223 Listener' element
```groovy
jsrlistener (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
    language: string ('groovy')                       [groovy]
) {
}
```
#### [jsrpostprocessor](#jsrpostprocessor)
Defines 'JSR223 PostProcessor' element
```groovy
jsrpostprocessor (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
    language: string ('groovy')                       [groovy]
) {
}
```
#### [jsrpreprocessor](#jsrpreprocessor)
Defines 'JSR223 PreProcessor' element
```groovy
jsrpreprocessor (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
    language: string ('groovy')                       [groovy]
) {
}
```
#### [jsrsampler](#jsrsampler)
Defines 'JSR223' sampler
```groovy
jsrsampler (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
    language: string ('groovy')                       [groovy]
) {
}
```
#### [jsrtimer](#jsrtimer)
Defines 'JSR223 Timer' element
```groovy
jsrtimer (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
    language: string ('groovy')                       [groovy]
) {
}
```
#### [login](#login)
Defines 'Login Config Element' config element
```groovy
login (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    username: string                                  
    password: string                                  
) {
}
```
#### [loop](#loop)
Defines 'Loop' controller
```groovy
loop (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    count: integer (1)                                [1..9223372036854775807]
    forever: boolean                                  
) {
}
```
#### [plan](#plan)
Defines 'Test Plan' element
```groovy
plan (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    serialized: boolean                               
    functionalMode: boolean                           
    tearDownOnShutdown: boolean (true)                
    classpath: string                                 
) {
}
```
#### [argument](#plan_argument)
Defines single user variable in arguments
```groovy
argument (
    name: string                                      
    value: string                                     
) {
}
```
#### [arguments](#plan_arguments)
Defines user variables element inside a test plan
```groovy
arguments (
    values: map                                       
) {
}
```
#### [poisson_timer](#poisson_timer)
Defines 'Poisson Random Timer' element
```groovy
poisson_timer (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    delay: long (300)                                 [0..9223372036854775807]
    range: double (100.0)                             [0..9223372036854775807]
) {
}
```
#### [precise_throughput](#precise_throughput)
Defines 'Precise Throughput Timer' element
```groovy
precise_throughput (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    target: double (100.0)                            [0..9223372036854775807]
    period: integer (3600)                            [0..9223372036854775807]
    duration: long (3600)                             [0..9223372036854775807]
    batchUsers: integer (1)                           [0..9223372036854775807]
    batchDelay: integer                               [0..9223372036854775807]
    samples: integer (10000)                          [0..9223372036854775807]
    percents: double (1.0)                            [0..9223372036854775807]
    seed: long                                        [0..9223372036854775807]
) {
}
```
#### [random](#random)
Defines 'Random Variable' config element
```groovy
random (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    perUser: boolean (true)                           
    minimum: integer                                  
    maximum: integer (2147483647)                     
    format: string                                    
    variable: string ('r')                            
    seed: long                                        
) {
}
```
#### [extract_regex](#extract_regex)
Defines 'Regular Expression Extractor' element
```groovy
extract_regex (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    applyTo: string ('parent')                        [parent, all, children, variable]
    field: string ('response_body')                   [response_body, response_unescaped, response_document, response_headers, response_code, response_message, request_headers, url]
    useEmptyValue: boolean                            
    defaultValue: string                              
    match: integer (1)                                [1..9223372036854775807]
    variable: string                                  
    expression: string                                
    template: string ('$1$')                          
) {
}
```
#### [section](#section)
Defines 'Critical Section' controller
```groovy
section (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    lock: string ('global_lock')                      
) {
}
```
#### [simple](#simple)
Defines 'Loop' controller
```groovy
simple (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
) {
}
```
#### [summary](#summary)
Defines 'Summary Report' element
```groovy
summary (
    name: string                                      
    comments: string
    enabled: boolean
    file: string                                      
    errorsOnly: boolean                               
    successesOnly: boolean                            
    assertions: boolean                               
    bytes: boolean                                    
    code: boolean                                     
    connectTime: boolean                              
    dataType: boolean                                 
    encoding: boolean                                 
    fieldNames: boolean                               
    fileName: boolean                                 
    hostname: boolean                                 
    idleTime: boolean                                 
    label: boolean                                    
    latency: boolean                                  
    message: boolean                                  
    requestHeaders: boolean                           
    responseData: boolean                             
    responseHeaders: boolean                          
    sampleCount: boolean                              
    samplerData: boolean                              
    sentBytes: boolean                                
    subresults: boolean                               
    success: boolean                                  
    threadCounts: boolean                             
    threadName: boolean                               
    time: boolean                                     
    timestamp: boolean                                
    url: boolean                                      
    xml: boolean
) {
}
```
#### [synchronizing_timer](#synchronizing_timer)
Defines 'Synchronizing Timer' element
```groovy
synchronizing_timer (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    users: integer                                    [0..9223372036854775807]
    timeout: long                                     [0..9223372036854775807]
) {
}
```
#### [throughput](#throughput)
Defines 'Throughput' element
```groovy
throughput (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    type: string                                      [constant, precise]
) {
}
```
#### [timer](#timer)
Defines 'Timer' element
```groovy
timer (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    type: string                                      [constant, uniform, gaussian, poisson, synchronizing]
) {
}
```
#### [transaction](#transaction)
Defines 'Transaction' controller
```groovy
transaction (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    timers: boolean                                   
    generate: boolean                                 
) {
}
```
#### [uniform_timer](#uniform_timer)
Defines 'Uniform Timer' element
```groovy
uniform_timer (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    delay: long (1000)                                [0..9223372036854775807]
    range: double (100.0)                             [0..9223372036854775807]
) {
}
```
#### [variable](#variable)
Defines single user variable
```groovy
variable (
    name: string                                      
    value: string                                     
    description: string                               
) {
}
```
#### [variables](#variables)
Defines 'User Defined Variables' config element
```groovy
variables (
    name: string                                      
    comments: string                                  
    enabled: boolean (true)                           
    values: map                                       
) {
}
```
#### [view](#view)
Defines 'View Result Tree' element
```groovy
view (
    name: string                                      
    comments: string
    enabled: boolean
    file: string                                      
    errorsOnly: boolean                               
    successesOnly: boolean                            
    assertions: boolean                               
    bytes: boolean                                    
    code: boolean                                     
    connectTime: boolean                              
    dataType: boolean                                 
    encoding: boolean                                 
    fieldNames: boolean                               
    fileName: boolean                                 
    hostname: boolean                                 
    idleTime: boolean                                 
    label: boolean                                    
    latency: boolean                                  
    message: boolean                                  
    requestHeaders: boolean                           
    responseData: boolean                             
    responseHeaders: boolean                          
    sampleCount: boolean                              
    samplerData: boolean                              
    sentBytes: boolean                                
    subresults: boolean                               
    success: boolean                                  
    threadCounts: boolean                             
    threadName: boolean                               
    time: boolean                                     
    timestamp: boolean                                
    url: boolean                                      
    xml: boolean
) {
}
```
#### [extract_xpath](#extract_xpath)
Defines 'XPath2 Extractor' element
```groovy
extract_xpath (
    name: string
    comments: string
    enabled: boolean (true)
    applyTo: string ('parent')                        [parent, all, children, variable]
    defaultValue: string
    match: integer                                    [0..9223372036854775807]
    variable: string
    expression: string
    namespaces: string
    fragment: boolean
) {
}
```
