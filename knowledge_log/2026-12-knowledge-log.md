# 2026年12月教学记录

<table>
  <thead>
    <tr>
      <th>日期</th>
      <th>概念</th>
      <th>领域</th>
      <th>难度</th>
      <th>一句话解释</th>
      <th>下一次讲解参考</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3">
        <a href="../daily_report/2026-12/2026-12-04-learning-report.html">2026-12-04</a>
      </td>
      <td>引用编号与正文引用 token 的映射</td>
      <td>计算机科学 / 软件工程 / 数据建模</td>
      <td>★★</td>
      <td>引用编号与正文引用 token 的映射，是把正文中的编号解析为具体证据资产，使是否引用某条证据变成可计算的集合关系。</td>
      <td>下一次可以设计引用编号异常测试矩阵，比较重复编号、越界编号、未知 token、资产重复和正文格式损坏时的处理路径。</td>
    </tr>
    <tr>
      <td>审查证据包边界校验</td>
      <td>软件工程 / 计算机科学 / 数据建模 / 大语言模型</td>
      <td>★★★</td>
      <td>审查证据包边界校验，是把当前评估允许引用的对象集合变成硬边界，防止审查或生成建议引用包外证据。</td>
      <td>下一次可以设计 evidence_context 缺失、越界引用、跨版本引用和多余字段四种场景的拒绝、过滤与降级决策表。</td>
    </tr>
    <tr>
      <td>高副作用操作的入口与数据库约束边界</td>
      <td>软件工程 / 数据库 / 计算机科学 / 安全</td>
      <td>★★★★</td>
      <td>高副作用操作的入口与数据库约束边界，是用应用层可写集合、访问条件和数据库 check constraint 共同保护会改变最终稿状态的操作。</td>
      <td>下一次可以设计 final_components 操作的状态机，比较 preview、generate、reject 和 downgrade 四种路径在权限、数据库约束和审计日志中的边界。</td>
    </tr>
<tr>
      <td rowspan="3">
        <a href="../daily_report/2026-12/2026-12-03-learning-report.html">2026-12-03</a>
      </td>
      <td>多来源输入的依赖谱系记录</td>
      <td>计算机科学 / 软件工程 / 数据建模 / 大语言模型</td>
      <td>★★</td>
      <td>依赖谱系记录是给生成结果附上输入来源和版本的可追溯清单。</td>
      <td>下一次可以围绕 source_revisions 与 chapter_dependencies 的合并边界，设计三层版本冲突时的报错和回退日志。</td>
    </tr>
    <tr>
      <td>内容摘要作为修订标识</td>
      <td>计算机科学 / 软件工程 / 数据建模</td>
      <td>★★★</td>
      <td>内容摘要作为修订标识，是用一组关键字段生成可比较的状态指纹。</td>
      <td>下一次可以设计 basis_hash 最小字段矩阵，比较缺少 sources、缺少 final、缺少 brief_revision 时审计和重新确认分别会受到什么影响。</td>
    </tr>
    <tr>
      <td>独立评估记录与 revision-bound review</td>
      <td>软件工程 / 计算机科学 / 数据建模 / 大语言模型</td>
      <td>★★★★</td>
      <td>revision-bound review 是把评估结果变成带编号、历史和输入依赖的可审计记录。</td>
      <td>下一次可以设计评估闭环字段，比较采纳、忽略、修改三种处置是否触发生成，并推演 assessment_required、confirmed_revision 与 revision 的状态边界。</td>
    </tr>
<tr>
      <td rowspan="3">
        <a href="../daily_report/2026-12/2026-12-02-learning-report.html">2026-12-02</a>
      </td>
      <td>生成输出的结构化契约拆分</td>
      <td>大语言模型 / 软件工程 / 计算机科学</td>
      <td>★★</td>
      <td>结构化契约拆分是让模型输出从自然语言变成可校验字段，从而支撑后续解析、依赖记录和评估。</td>
      <td>下一次可以围绕 expanded_brief 的 topic、scope、background 字段设计解析失败测试矩阵，比较拒绝、自动修复和人工降级三种路径。</td>
    </tr>
    <tr>
      <td>版本绑定的内容读取与兼容回退</td>
      <td>计算机科学 / 软件工程 / 数据建模</td>
      <td>★★★</td>
      <td>版本绑定的内容读取是让内容读取同时携带来源版本、知识版本和修订标识，并在旧数据缺字段时按冻结依据回退。</td>
      <td>下一次可以比较 brief_source_id、knowledge_version_id 和 content_revision 三层版本，设计版本冲突时的错误码与回退日志。</td>
    </tr>
    <tr>
      <td>上游变更触发的再确认阻塞</td>
      <td>软件工程 / 计算机科学 / 数据建模 / 大语言模型</td>
      <td>★★★★</td>
      <td>上游变更触发的再确认阻塞是让确认绑定版本和上游状态，在 brief 变化或确认版本落后时阻止最终确认。</td>
      <td>下一次可以设计确认状态机，用 brief_reconfirmation_required、confirmed_revision、revision 和 assessment_required 推演最终确认的阻塞与放行条件。</td>
    </tr>
<tr>
      <td rowspan="3">
        <a href="../daily_report/2026-12/2026-12-01-learning-report.html">2026-12-01</a>
      </td>
      <td>结构化 LLM 输出的严格解析与降级策略</td>
      <td>大语言模型 / 软件工程 / 计算机科学</td>
      <td>★★</td>
      <td>结构化 LLM 输出的严格解析与降级策略，是把模型文本变成系统可安全消费数据时，对格式、契约和可信度进行分层裁决的处理方式。</td>
      <td>下一次可以围绕一个具体 JSON schema，设计解析失败测试矩阵，比较拒绝、自动修复和人工降级三种路径的适用条件。</td>
    </tr>
    <tr>
      <td>重复请求指纹与可重试/冲突语义分离</td>
      <td>计算机科学 / 软件工程 / 数据建模</td>
      <td>★★★</td>
      <td>重复请求指纹与可重试/冲突语义分离，是用稳定业务字段标识同一请求，并把网络重发、用户重复提交和真实内容冲突分成不同处理路径的幂等设计。</td>
      <td>下一次可以比较 client token、业务指纹和请求哈希三种幂等标识，分析它们在重试、审计和冲突覆盖场景中的边界。</td>
    </tr>
    <tr>
      <td>多观测点故障证据归一化与抑制窗口</td>
      <td>分布式系统 / 软件工程 / 可观测性 / 计算机科学</td>
      <td>★★★★</td>
      <td>多观测点故障证据归一化与抑制窗口，是把多个来源、多个时间点的故障信号整理成可解释归因结论，同时避免关键证据被重复告警淹没的处理方法。</td>
      <td>下一次可以设计一个故障类别决策表，用时间窗、来源层、证据强度和状态变化字段，推演不同告警组合下的归因结果。</td>
    </tr>
  </tbody>
</table>
