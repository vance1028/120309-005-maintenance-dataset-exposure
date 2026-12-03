# 城市巡检端的合成诊断视图与追溯授权

## 现场口径

logs 的 field 明示诊断类型，bind 提供槽与工单的有效起止。members 给该合成厂商及其代理的 stableReceiver。grants 指允许见的原始工单，summaries 为可算的桶定义，deliveries 是曾实际领取内容的桶、所含条目数及不可替换的版本。合成桶按精确计数导致差值仅余一项的情况核对。 已撤销的原授权为历史证据。不能因撤销就把已实际看过的桶从组合审查中去掉。 policy 的 unknownRange 是每个受限原子计数的已知非负闭区间，除题面已领和可公开单项外无其他先验。一个请求是否可实领，按受限值在所有已领或投递不明的观察与本请求下是否仍有 policy 指定的不同可能值判断。区间上报得包含真实值，桶定义半开；汇总示例数据另有现场事实，历史实领计数不能重算。 boundedCase 是另一个工位的一组候选统计，R、S、T 为各有一笔受保护且取值在规定范围的读数。已有两笔聚合可用于复核新领件产生的额外确定性。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。
