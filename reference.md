#### [after](#after) - defines tear down group ('TearDown Group') element
```groovy
after (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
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
#### [aggregate](#aggregate) - Defines 'Aggregate Report' element
```groovy
aggregate (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    file: string                                      
) {
}
```
#### [ajp](#ajp) - defines 'AJP Request' sampler
```groovy
ajp (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    path: string                                      
    multipart: boolean                                
    encoding: string                                  
    port: integer                                     [1..65535]
    keepAlive: boolean (true)                         
    browserCompatibleMultipart: boolean               
    domain: string                                    
    protocol: string                                  
    autoRedirects: boolean                            
    method: string                                    
    followRedirects: boolean (true)                   
    downloadEmbeddedResources: boolean                
    embeddedConcurrent: boolean                       
    embeddedConcurrentDownloads: integer (6)          
    embeddedResourceUrl: string                       
    saveAsMD5: boolean                                
) {
}
```
#### [argument](#argument) - defines single user variable in arguments
```groovy
argument (
    name: string                                      
    value: string                                     
) {
}
```
#### [arguments](#arguments) - defines user variables element inside a test plan
```groovy
arguments (
    values: map                                       
) {
}
```
#### [assert_duration](#assert_duration) - defines 'Duration Assertion' element
```groovy
assert_duration (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    applyTo: string ('all')                           [all, parent, children, variable]
    duration: integer                                 [0..9223372036854775807]
) {
}
```
#### [assert_json](#assert_json) - defines 'JSON Assertion' element
```groovy
assert_json (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    jpath: string ('$.')                              
    assertValue: boolean                              
    assertAsRegex: boolean (true)                     
    value: string                                     
    expectNull: boolean                               
    invert: boolean                                   
) {
}
```
#### [assert_md5hex](#assert_md5hex) - defines 'MD5Hex Assertion' element
```groovy
assert_md5hex (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    value: string                                     
) {
}
```
#### [assert_response](#assert_response) - defines 'Response Assertion' element
```groovy
assert_response (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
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
#### [assert_size](#assert_size) - defines 'Size Assertion' element
```groovy
assert_size (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    applyTo: string ('all')                           [all, parent, children, variable]
    variable: string                                  
    field: string ('response_data')                   [response_data, response_body, response_code, response_message, response_headers]
    rule: string ('eq')                               [contains, matches, equals, substring]
    size: integer                                     [0..9223372036854775807]
) {
}
```
#### [assert_xpath](#assert_xpath) - defines 'XPath Assertion' element
```groovy
assert_xpath (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    applyTo: string ('all')                           [all, parent, children, variable]
    variable: string                                  
    xpath: string ('/')                               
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
#### [authorization](#authorization) - defines single authorization entry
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
#### [authorizations](#authorizations) - defines 'Authorization' config element
```groovy
authorizations (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
) {
}
```
#### [backend](#backend) - defines 'Backend Listener' element
```groovy
backend (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    classname: string ('org.apache.jmeter.visualizers.backend.influxdb.InfluxdbBackendListenerClient')
    queueSize: integer ('5000')                       [1..9223372036854775807]
) {
}
```
#### [before](#before) - Defines setup group ('SetUp Group') element
```groovy
before (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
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
#### [body](#body) - Defines body for 'HTTP Request' sampler
```groovy
body (
    file: string                                      
    inline: string                                    
    encoding: string ('UTF-8')                        
) {
}
```
#### [cache](#cache) - defines 'HTTP Cache Manager' config element
```groovy
cache (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    clearEachIteration: boolean                       
    useExpires: boolean (true)                        
    maxSize: integer (5000)                           [0..9223372036854775807]
    useUserConfig: boolean                            
) {
}
```
#### [check_request](#check_request) - defines simplified version of request assertions
```groovy
check_request (
    applyTo: string ('all')                           [all, parent, children, variable]
) {
}
```
#### [check_response](#check_response) - defines simplified version of response assertions
```groovy
check_response (
    applyTo: string ('all')                           [all, parent, children, variable]
) {
}
```
#### [check_size](#check_size) - defines simplified version of 'Size Assertion' element
```groovy
check_size (
    applyTo: string ('all')                           [all, parent, children, variable]
) {
}
```
#### [constant_throughput](#constant_throughput) - defines 'Constant Throughput Timer' element
```groovy
constant_throughput (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
    target: double                                    [0..9223372036854775807]
    basedOn: string ('user')                          [user, all_users, all_users_shared, all_users_in_group, all_users_in_group_shared]
) {
}
```
#### [constant_timer](#constant_timer) - defines 'Constant Timer' element
```groovy
constant_timer (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
    delay: long (300)                                 [0..9223372036854775807]
) {
}
```
#### [cookie](#cookie) - defines single cookie element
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
#### [cookies](#cookies) - defines 'HTTP Cookie Manager' config element
```groovy
cookies (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    clearEachIteration: boolean (true) 
    policy: string ('standard')                       [standard, compatibility, netscape, standard-strict, best-match, rfc2109, rfc2965, default, ignoreCookies]
    useUserConfig: boolean
) {
}
```
#### [counter](#counter) - defines 'Counter' config element
```groovy
counter (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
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
#### [extract_css](#extract_css) - defines 'CSS Selector Extractor' element
```groovy
extract_css (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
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
#### [csv](#csv) - defines 'CSV Data Set Config' config element
```groovy
csv (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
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
#### [debug](#debug) - defines 'Debug' sampler
```groovy
debug (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    displayJMeterProperties: boolean                  
    displayJMeterVariables: boolean                   
    displaySystemProperties: boolean                  
) {
}
```
#### [defaults](#defaults) - defines 'HTTP Request Defaults' config element
```groovy
defaults (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    protocol: string ('http')                         
    domain: string                                    
    port: integer (80)                                
    method: string ('GET')                            
    path: string                                      
    encoding: string                                  
    impl: string                                      
    connectTimeout: string                            
    responseTimeout: string                           
    downloadEmbeddedResources: boolean                
    embeddedConcurrent: boolean                       
    embeddedConcurrentDownloads: integer (6)          
    embeddedResourceUrl: string                       
    ipSource: string                                  
    ipSourceType: string                              [hostname, device, deviceIp4, deviceIp6]
    proxySchema: string                               
    proxyHost: string                                 
    proxyPort: string                                 
    proxyUser: string                                 
    proxyPassword: string                             
    saveAsMD5: boolean                                
) {
}
```
#### [execute](#execute) - defines generic execution controller (includes 'If', 'While', 'Once Only' and others)
```groovy
execute (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    type: string                                      [if, while, once, interleave, random, order, percent, total, runtime, switch]
) {
}
```
#### [execute_if](#execute_if) - defines 'If' controller
```groovy
execute_if (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    condition: string                                 
    useExpression: boolean (true)                     
    evaluateAll: boolean                              
) {
}
```
#### [execute_interleave](#execute_interleave) - defines 'Interleave' controller
```groovy
execute_interleave (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    ignore: boolean                                   
    acrossUsers: boolean                              
) {
}
```
#### [execute_once](#execute_once) - defines 'Once Only' controller
```groovy
execute_once (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
) {
}
```
#### [execute_order](#execute_order) - defines 'Random Order' controller
```groovy
execute_order (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
) {
}
```
#### [execute_percent](#execute_percent) - defines 'Throughput (Percent)' controller
```groovy
execute_percent (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    percent: integer (100)                            [0..100]
    perUser: boolean                                  
) {
}
```
#### [execute_random](#execute_random) - defines 'Random' controller
```groovy
execute_random (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    ignore: boolean                                   
) {
}
```
#### [execute_runtime](#execute_runtime) - defines 'Runtime' controller
```groovy
execute_runtime (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    runtime: integer (1)                              [0..9223372036854775807]
) {
}
```
#### [execute_switch](#execute_switch) - defines 'Switch' controller
```groovy
execute_switch (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    value: string ('0')                               
) {
}
```
#### [execute_total](#execute_total) - defines 'Throughput (Total)' controller
```groovy
execute_total (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    total: integer (1)                                [0..9223372036854775807]
    perUser: boolean                                  
) {
}
```
#### [execute_while](#execute_while) - defines 'While' controller
```groovy
execute_while (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    condition: string                                 
) {
}
```
#### [file](#file) - defines single file upload for 'HTTP Request' sampler
```groovy
file (
    file: string                                      
    name: object                                      
    type: boolean                                     
) {
}
```
#### [files](#files) - defines files upload for 'HTTP Request' sampler
```groovy
files {
}
```
#### [flow](#flow) - defines 'Flow Control Action' sampler
```groovy
flow (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    action: string ('pause')                          [pause, stop, stop_now, restart_next_loop, start_next, break]
    target: string ('current')                        [current, all]
    duration: integer ('0')                           [0..9223372036854775807]
) {
}
```
#### [for_each](#for_each) - defines 'ForEach' controller
```groovy
for_each (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    in: string                                        
    out: string                                       
    separator: boolean (true)                         
    start: integer                                    
    end: integer (1)                                  
) {
}
```
#### [gaussian_timer](#gaussian_timer) - defines 'Gaussian Random Timer' element
```groovy
gaussian_timer (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
    delay: long (100)                                 [0..9223372036854775807]
    range: double (300.0)                             [0..9223372036854775807]
) {
}
```
#### [group](#group) - Defines users group ('Thread Group') element
```groovy
group (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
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
#### [header](#header) - defines single header
```groovy
header (
    name: string                                      
    value: string                                     
) {
}
```
#### [headers](#headers) - defines 'HTTP Header Manager' config element
```groovy
headers (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    values: map                                       
) {
}
```
#### [http](#http) - defines 'HTTP Request' sampler
```groovy
http (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    path: string                                      
    multipart: boolean                                
    encoding: string                                  
    port: integer                                     [1..65535]
    keepAlive: boolean (true)                         
    browserCompatibleMultipart: boolean               
    domain: string                                    
    protocol: string                                  
    autoRedirects: boolean                            
    method: string                                    
    followRedirects: boolean (true)                   
    impl: string                                      
    connectTimeout: string                            
    responseTimeout: string                           
    downloadEmbeddedResources: boolean                
    embeddedConcurrent: boolean                       
    embeddedConcurrentDownloads: integer (6)          
    embeddedResourceUrl: string                       
    ipSource: string                                  
    ipSourceType: string                              [hostname, device, deviceIp4, deviceIp6]
    proxySchema: string                               
    proxyHost: string                                 
    proxyPort: string                                 
    proxyUser: string                                 
    proxyPassword: string                             
    saveAsMD5: boolean                                
) {
}
```
#### [include](#include) - defines 'Include' controller
```groovy
include (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    file: string                                      
) {
}
```
#### [insert](#insert) - defines insert element for external script
```groovy
insert (
    file: string                                      
) {
}
```
#### [extract_json](#extract_json) - defines 'JSON Extractor' element
```groovy
extract_json (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    applyTo: string ('parent')                        [parent, all, children, variable]
    defaultValues: string                             
    matches: integer ([1])                            [1..9223372036854775807]
    variables: string                                 
    expressions: string                               
    concatenation: boolean                            
) {
}
```
#### [jsrassertion](#jsrassertion) - defines 'JSR223 Assertion' element
```groovy
jsrassertion (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    language: string ('groovy')                       [groovy]
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
) {
}
```
#### [jsrlistener](#jsrlistener) - defines 'JSR223 Listener' element
```groovy
jsrlistener (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    language: string ('groovy')                       [groovy]
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
) {
}
```
#### [jsrpostprocessor](#jsrpostprocessor) - defines 'JSR223 PostProcessor' element
```groovy
jsrpostprocessor (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    language: string ('groovy')                       [groovy]
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
) {
}
```
#### [jsrpreprocessor](#jsrpreprocessor) - defines 'JSR223 PreProcessor' element
```groovy
jsrpreprocessor (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    language: string ('groovy')                       [groovy]
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
) {
}
```
#### [jsrsampler](#jsrsampler) - defines 'JSR223' sampler
```groovy
jsrsampler (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    language: string ('groovy')                       [groovy]
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
) {
}
```
#### [jsrtimer](#jsrtimer) - defines 'JSR223 Timer' element
```groovy
jsrtimer (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    language: string ('groovy')                       [groovy]
    inline: string                                    
    cacheKey: boolean (true)                          
    file: string                                      
    parameters: string                                
) {
}
```
#### [login](#login) - defines 'Login Config Element' config element
```groovy
login (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    username: string                                  
    password: string                                  
) {
}
```
#### [loop](#loop) - defines 'Loop' controller
```groovy
loop (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    count: integer (1)                                [1..9223372036854775807]
    forever: boolean                                  
) {
}
```
#### [param](#param) - defines single parameter for 'HTTP Request' sampler
```groovy
param (
    name: string                                      
    value: object                                     
    encoded: boolean                                  
    encoding: string ('UTF-8')                        
) {
}
```
#### [params](#params) - defines parameters for 'HTTP Request' sampler
```groovy
params (
    values: map                                       
) {
}
```
#### [plan](#plan) - defines 'Test Plan' element
```groovy
plan (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    serialized: boolean                               
    functionalMode: boolean                           
    tearDownOnShutdown: boolean                       
    classpath: string                                 
) {
}
```
#### [poisson_timer](#poisson_timer) - defines 'Poisson Random Timer' element
```groovy
poisson_timer (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
    delay: long (300)                                 [0..9223372036854775807]
    range: double (100.0)                             [0..9223372036854775807]
) {
}
```
#### [precise_throughput](#precise_throughput) - defines 'Precise Throughput Timer' element
```groovy
precise_throughput (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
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
#### [random](#random) - defines 'Random Variable' config element
```groovy
random (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    perUser: boolean (true)                           
    minimum: integer                                  
    maximum: integer (2147483647)                     
    format: string                                    
    variable: string ('r')                            
    seed: long                                        
) {
}
```
#### [extract_regex](#extract_regex) - defines 'Regular Expression Extractor' element
```groovy
extract_regex (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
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
#### [section](#section) - defines 'Critical Section' controller
```groovy
section (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
    lock: string ('global_lock')                      
) {
}
```
#### [simple](#simple) - defines 'Simple' controller
```groovy
simple (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
) {
}
```
#### [summary](#summary) - defines 'Summary Report' element
```groovy
summary (
    enabled: boolean (true)                           
    comments: string                                  
    name: string                                      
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
#### [synchronizing_timer](#synchronizing_timer) - Defines 'Synchronizing Timer' element
```groovy
synchronizing_timer (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
    users: integer                                    [0..9223372036854775807]
    timeout: long                                     [0..9223372036854775807]
) {
}
```
#### [throughput](#throughput) - defines 'Throughput' element
```groovy
throughput (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
    type: string                                      [constant, precise]
) {
}
```
#### [timer](#timer) - defines 'Timer' element
```groovy
timer (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
    type: string                                      [constant, uniform, gaussian, poisson, synchronizing]
) {
}
```
#### [transaction](#transaction) - defines 'Transaction' controller
```groovy
transaction (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
    timers: boolean                                   
    generate: boolean                                 
) {
}
```
#### [uniform_timer](#uniform_timer) - defines 'Uniform Timer' element
```groovy
uniform_timer (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
    delay: long (1000)                                [0..9223372036854775807]
    range: double (100.0)                             [0..9223372036854775807]
) {
}
```
#### [variable](#variable) - defines single user variable
```groovy
variable (
    name: string                                      
    value: string                                     
    description: string                               
) {
}
```
#### [variables](#variables) - defines 'User Defined Variables' config element
```groovy
variables (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
    values: map                                       
) {
}
```
#### [extract_xpath](#extract_xpath) - defines 'XPath2 Extractor' element
```groovy
extract_xpath (
    enabled: boolean (true)                           
    name: string                                      
    comments: string                                  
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
