#### [after](#after) - defines tear down group ('TearDown Group') element
```groovy
after (
    comments: string                                  
    name: string                                      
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
#### [aggregate](#aggregate) - defines 'Aggregate Report' element
```groovy
aggregate (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    file: string                                      
) {
}
```
#### [ajp](#ajp) - defines 'AJP Request' sampler
```groovy
ajp (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    port: integer                                     [1..65535]
    multipart: boolean                                
    browserCompatibleMultipart: boolean               
    domain: string                                    
    encoding: string                                  
    autoRedirects: boolean                            
    followRedirects: boolean (true)                   
    path: string                                      
    protocol: string                                  
    keepAlive: boolean (true)                         
    method: string                                    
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    applyTo: string ('all')                           [all, parent, children, variable]
    duration: long                                    [0..9223372036854775807]
) {
}
```
#### [assert_json](#assert_json) - defines 'JSON Assertion' element
```groovy
assert_json (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    value: string                                     
) {
}
```
#### [assert_response](#assert_response) - defines 'Response Assertion' element
```groovy
assert_response (
    comments: string                                  
    name: string                                      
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
#### [assert_size](#assert_size) - defines 'Size Assertion' element
```groovy
assert_size (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    applyTo: string ('all')                           [all, parent, children, variable]
    variable: string                                  
    field: string ('response_data')                   [response_data, response_body, response_code, response_message, response_headers]
    rule: string ('eq')                               [contains, matches, equals, substring]
    size: long                                        [0..9223372036854775807]
) {
}
```
#### [assert_xpath](#assert_xpath) - defines 'XPath Assertion' element
```groovy
assert_xpath (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    clearEachIteration: boolean                       
    useUserConfig: boolean                            
) {
}
```
#### [backend](#backend) - defines 'Backend Listener' element
```groovy
backend (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    classname: string ('org.apache.jmeter.visualizers.backend.influxdb.InfluxdbBackendListenerClient')
    queueSize: integer (5000)                         [1..9223372036854775807]
) {
}
```
#### [before](#before) - defines setup group ('SetUp Group') element
```groovy
before (
    comments: string                                  
    name: string                                      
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
#### [body](#body) - defines body for 'HTTP Request' sampler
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    target: double                                    [0..9223372036854775807]
    basedOn: string ('user')                          [user, all_users, all_users_shared, all_users_in_group, all_users_in_group_shared]
) {
}
```
#### [constant_timer](#constant_timer) - defines 'Constant Timer' element
```groovy
constant_timer (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    clearEachIteration: boolean                       
    policy: string ('standard')                       [standard, compatibility, netscape, standard-strict, best-match, rfc2109, rfc2965, default, ignoreCookies]
    useUserConfig: boolean                            
) {
}
```
#### [counter](#counter) - defines 'Counter' config element
```groovy
counter (
    comments: string                                  
    name: string                                      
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
#### [extract_css](#extract_css) - defines 'CSS Selector Extractor' element
```groovy
extract_css (
    comments: string                                  
    name: string                                      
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
#### [csv](#csv) - defines 'CSV Data Set Config' config element
```groovy
csv (
    comments: string                                  
    name: string                                      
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
#### [debug](#debug) - defines 'Debug' sampler
```groovy
debug (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    displayJMeterProperties: boolean                  
    displayJMeterVariables: boolean                   
    displaySystemProperties: boolean                  
) {
}
```
#### [defaults](#defaults) - defines 'HTTP Request Defaults' config element
```groovy
defaults (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
#### [dns](#dns) - defines 'DNS Cache Manager' element
```groovy
dns (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    clearEachIteration: boolean                       
    useSystem: boolean (true)                         
    servers: string                                   
    values: map                                       
) {
}
```
#### [host](#host) - defines static table host
```groovy
host (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    name: string                                      
    address: string                                   
) {
}
```
#### [execute](#execute) - defines generic execution controller (includes 'If', 'While', 'Once Only' and others)
```groovy
execute (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    type: string                                      [if, while, once, interleave, random, order, percent, total, runtime, switch]
) {
}
```
#### [execute_if](#execute_if) - defines 'If' controller
```groovy
execute_if (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    condition: string                                 
    useExpression: boolean (true)                     
    evaluateAll: boolean                              
) {
}
```
#### [execute_interleave](#execute_interleave) - defines 'Interleave' controller
```groovy
execute_interleave (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    ignore: boolean                                   
    acrossUsers: boolean                              
) {
}
```
#### [execute_once](#execute_once) - defines 'Once Only' controller
```groovy
execute_once (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
) {
}
```
#### [execute_order](#execute_order) - defines 'Random Order' controller
```groovy
execute_order (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
) {
}
```
#### [execute_percent](#execute_percent) - defines 'Throughput (Percent)' controller
```groovy
execute_percent (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    percent: integer (100)                            [0..100]
    perUser: boolean                                  
) {
}
```
#### [execute_random](#execute_random) - defines 'Random' controller
```groovy
execute_random (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    ignore: boolean                                   
) {
}
```
#### [execute_runtime](#execute_runtime) - defines 'Runtime' controller
```groovy
execute_runtime (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    runtime: integer (1)                              [0..9223372036854775807]
) {
}
```
#### [execute_switch](#execute_switch) - defines 'Switch' controller
```groovy
execute_switch (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    value: string ('0')                               
) {
}
```
#### [execute_total](#execute_total) - defines 'Throughput (Total)' controller
```groovy
execute_total (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    total: integer (1)                                [0..9223372036854775807]
    perUser: boolean                                  
) {
}
```
#### [execute_while](#execute_while) - defines 'While' controller
```groovy
execute_while (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
files (
) {
}
```
#### [flow](#flow) - defines 'Flow Control Action' sampler
```groovy
flow (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    action: string ('pause')                          [pause, stop, stop_now, restart_next_loop, start_next, break]
    target: string ('current')                        [current, all]
    duration: integer ('0')                           [0..9223372036854775807]
) {
}
```
#### [for_each](#for_each) - defines 'ForEach' controller
```groovy
for_each (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    delay: long (100)                                 [0..9223372036854775807]
    range: double (300.0)                             [0..9223372036854775807]
) {
}
```
#### [group](#group) - defines users group ('Thread Group') element
```groovy
group (
    comments: string                                  
    name: string                                      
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    values: map                                       
) {
}
```
#### [http](#http) - defines 'HTTP Request' sampler
```groovy
http (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    port: integer                                     [1..65535]
    multipart: boolean                                
    browserCompatibleMultipart: boolean               
    domain: string                                    
    encoding: string                                  
    autoRedirects: boolean                            
    followRedirects: boolean (true)                   
    path: string                                      
    protocol: string                                  
    keepAlive: boolean (true)                         
    method: string                                    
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
#### [jdbc](#jdbc) - defines 'JDBC Config' or 'JDBC Request' element
```groovy
jdbc (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    datasource: string                                
    use: string                                       
) {
}
```
#### [autocommit](#autocommit) - defines autocommit 'JDBC Request' sampler
```groovy
autocommit (
    value: boolean (true)                             
) {
}
```
#### [callable](#callable) - defines query properties part of 'JDBC Request' sampler (callable type)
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
#### [commit](#commit) - defines commit 'JDBC Request' sampler
```groovy
commit (
) {
}
```
#### [jdbc_config](#jdbc_config) - defines 'JDBC Config' element
```groovy
jdbc_config (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    datasource: string                                
) {
}
```
#### [connection](#connection) - defines 'JDBC Connection' element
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
#### [execute](#execute) - defines query properties part of 'JDBC Request' sampler (update and prepared update type)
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
#### [init](#init) - defines 'JDBC Init' element
```groovy
init (
    inline: list                                      
    file: string                                      
) {
}
```
#### [param](#param) - defines JDBC Query paratemter
```groovy
param (
    value: object                                     
    type: string                                      
) {
}
```
#### [params](#params) - defines JDBC Query parameters
```groovy
params (
) {
}
```
#### [pool](#pool) - defines 'JDBC Pool' element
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
#### [jdbc_postprocessor](#jdbc_postprocessor) - defines 'JDBC PostProcessor' element
```groovy
jdbc_postprocessor (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    use: string                                       
) {
}
```
#### [jdbc_preprocessor](#jdbc_preprocessor) - defines 'JDBC PreProcessor' element
```groovy
jdbc_preprocessor (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    use: string                                       
) {
}
```
#### [query](#query) - defines query properties part of 'JDBC Request' sampler (select and prepared update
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
#### [jdbc_request](#jdbc_request) - defines 'JDBC Request' sampler
```groovy
jdbc_request (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    use: string                                       
) {
}
```
#### [rollback](#rollback) - defines rollback 'JDBC Request' sampler
```groovy
rollback (
) {
}
```
#### [validation](#validation) - defines 'JDBC Validation' element
```groovy
validation (
    idle: boolean (true)                              
    timeout: long (5000)                              
    query: string                                     
) {
}
```
#### [extract_json](#extract_json) - defines 'JSON Extractor' element
```groovy
extract_json (
    comments: string                                  
    name: string                                      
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
#### [jsrassertion](#jsrassertion) - defines 'JSR223 Assertion' element
```groovy
jsrassertion (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    cacheKey: boolean (true)                          
    language: string ('groovy')                       [groovy]
    inline: string                                    
    file: string                                      
    parameters: string                                
) {
}
```
#### [jsrlistener](#jsrlistener) - defines 'JSR223 Listener' element
```groovy
jsrlistener (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    cacheKey: boolean (true)                          
    language: string ('groovy')                       [groovy]
    inline: string                                    
    file: string                                      
    parameters: string                                
) {
}
```
#### [jsrpostprocessor](#jsrpostprocessor) - defines 'JSR223 PostProcessor' element
```groovy
jsrpostprocessor (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    cacheKey: boolean (true)                          
    language: string ('groovy')                       [groovy]
    inline: string                                    
    file: string                                      
    parameters: string                                
) {
}
```
#### [jsrpreprocessor](#jsrpreprocessor) - defines 'JSR223 PreProcessor' element
```groovy
jsrpreprocessor (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    cacheKey: boolean (true)                          
    language: string ('groovy')                       [groovy]
    inline: string                                    
    file: string                                      
    parameters: string                                
) {
}
```
#### [jsrsampler](#jsrsampler) - defines 'JSR223' sampler
```groovy
jsrsampler (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    cacheKey: boolean (true)                          
    language: string ('groovy')                       [groovy]
    inline: string                                    
    file: string                                      
    parameters: string                                
) {
}
```
#### [jsrtimer](#jsrtimer) - defines 'JSR223 Timer' element
```groovy
jsrtimer (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    cacheKey: boolean (true)                          
    language: string ('groovy')                       [groovy]
    inline: string                                    
    file: string                                      
    parameters: string                                
) {
}
```
#### [login](#login) - defines 'Login Config Element' config element
```groovy
login (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    username: string                                  
    password: string                                  
) {
}
```
#### [loop](#loop) - defines 'Loop' controller
```groovy
loop (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    delay: long (300)                                 [0..9223372036854775807]
    range: double (100.0)                             [0..9223372036854775807]
) {
}
```
#### [precise_throughput](#precise_throughput) - defines 'Precise Throughput Timer' element
```groovy
precise_throughput (
    comments: string                                  
    name: string                                      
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
#### [random](#random) - defines 'Random Variable' config element
```groovy
random (
    comments: string                                  
    name: string                                      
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
#### [extract_regex](#extract_regex) - defines 'Regular Expression Extractor' element
```groovy
extract_regex (
    comments: string                                  
    name: string                                      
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
#### [section](#section) - defines 'Critical Section' controller
```groovy
section (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    lock: string ('global_lock')                      
) {
}
```
#### [simple](#simple) - defines 'Loop' controller
```groovy
simple (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
) {
}
```
#### [summary](#summary) - defines 'Summary Report' element
```groovy
summary (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
#### [synchronizing_timer](#synchronizing_timer) - defines 'Synchronizing Timer' element
```groovy
synchronizing_timer (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    users: integer                                    [0..9223372036854775807]
    timeout: long                                     [0..9223372036854775807]
) {
}
```
#### [throughput](#throughput) - defines 'Throughput' element
```groovy
throughput (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    type: string                                      [constant, precise]
) {
}
```
#### [timer](#timer) - defines 'Timer' element
```groovy
timer (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    type: string                                      [constant, uniform, gaussian, poisson, synchronizing]
) {
}
```
#### [transaction](#transaction) - defines 'Transaction' controller
```groovy
transaction (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    timers: boolean                                   
    generate: boolean                                 
) {
}
```
#### [uniform_timer](#uniform_timer) - defines 'Uniform Timer' element
```groovy
uniform_timer (
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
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
    comments: string                                  
    name: string                                      
    enabled: boolean (true)                           
    values: map                                       
) {
}
```
#### [extract_xpath](#extract_xpath) - defines 'XPath2 Extractor' element
```groovy
extract_xpath (
        comments: string
        name: string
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
