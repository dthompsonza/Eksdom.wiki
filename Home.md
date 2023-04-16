Work to do:

1. Get integration with ESP API working [✔]
2. Get logic in place to determine when next loadshedding event will occur [ ]
3. Logging (Serilog + Seq) [ ]
4. Build process to make installable/deployable [ ]
5. Do something else [ ]

Whoops-List:

1. Caching has only been implemented on sync Get calls in Client, move caching to Internal `InternalGetAsync<>`
2. Rename project `Integration.EskomSePush` to `Integration.EskomSePush.Client`