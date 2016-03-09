PowerDNS提供的hook

在PowerDNS中，对域名递归查询提供了了4个查询钩子用于对DNS功能进行扩展
1. preresolve
preresolve钩子在DNS查询前被调用，他可以直接返回一条DNS记录给客户端，也可以封禁掉某些域名解析，还可以用来对付针对DNS进行攻击的工具。

2. postresolve
postresolve钩子在递归查询结束之后，结果返回给客户端之前被调用，这个钩子一般用来修改DNS的查询结果。

3. nxdomain
当你查询的某个域名是不存在的时候，nxdomain钩子就开始起作用了，这个钩子的可应用范围也很广泛。

4. nodata
nxdomain钩子和nxdomain钩子有点类似，但nxdomain钩子是在域名存在，但没有这个查询类型的时候生效。

使用preresolve钩子可以实现智能GEO DNS解析：
function preresolve ( remoteip, domain, qtype )
    pdnslog("a test message.. received query "..domain.." from "..remoteip.." on "..getlocaladdress());
    ret={}
    if qtype ~= pdns.A then return -1, ret end --非A记录查询跳过，后端查询
    local ips = {"xxx.xxx.xxx.xxx/xx", "xxx.xxx.xxx.xx/xx", ......}
    if matchnetmask(remoteip, ips) and domain == "......."
        then
            ret[1]= {qtype=pdns.A, content="xxx.xxx.xxx.xxx", ttl=86400}
            setvariable()
            return 0, ret
        else
            setvariable()
            return -1, ret 
        end
    end
