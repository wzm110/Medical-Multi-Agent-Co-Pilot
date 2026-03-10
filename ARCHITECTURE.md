# 医学智能体系统架构图

## 整体系统架构

```mermaid
graph TD
    subgraph "前端层"
        A[agent-chat-ui\nNext.js聊天界面] -->|用户交互| B[LangGraph UI\n可视化界面]
    end

    subgraph "后端层"
        C[LangGraph Dev Server\n开发服务器] -->|管理| D[医学多智能体系统\nLangGraph工作流]
        E[FastAPI服务\napp.graphrag_fastapi:app] -->|提供API| F[Graph RAG接口\n医学知识图谱]
    end

    subgraph "数据层"
        G[data文件夹\n医学教材数据] -->|预处理| H[结构化CSV数据\n按科室分类]
        H -->|提供知识| F
    end

    subgraph "智能体核心"
        D -->|包含| I[症状采集智能体\nsymptom_agent]
        D -->|包含| J[分诊调度智能体\ntriage_agent]
        D -->|包含| K1[心血管内科智能体\ncardiology_agent]
        D -->|包含| K2[呼吸内科智能体\nrespiratory_agent]
        D -->|包含| K3[消化内科智能体\ngastro_agent]
        D -->|包含| L[决策融合智能体\nfusion_agent]
        D -->|包含| M[CPubMed工具节点\n医学知识查询]
        D -->|包含| N[标记专科完成节点\n跟踪处理状态]
    end

    B -->|调用| C
    A -->|调用| E
    I -->|症状信息| J
    J -->|分诊结果| K1
    J -->|分诊结果| K2
    J -->|分诊结果| K3
    K1 -->|专科建议| N
    K2 -->|专科建议| N
    K3 -->|专科建议| N
    N -->|处理状态| L
    L -->|查询医学知识| M
    M -->|知识结果| L
    L -->|最终诊断| B
    F -->|知识支持| J
    F -->|知识支持| K1
    F -->|知识支持| K2
    F -->|知识支持| K3
    F -->|知识支持| L

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style C fill:#bfb,stroke:#333,stroke-width:2px
    style D fill:#ffb,stroke:#333,stroke-width:2px
    style E fill:#bfb,stroke:#333,stroke-width:2px
    style F fill:#fbb,stroke:#333,stroke-width:2px
    style G fill:#bbb,stroke:#333,stroke-width:2px
    style H fill:#bbb,stroke:#333,stroke-width:2px
    style I fill:#ccf,stroke:#333,stroke-width:2px
    style J fill:#cfc,stroke:#333,stroke-width:2px
    style K1 fill:#fcc,stroke:#333,stroke-width:2px
    style K2 fill:#fcc,stroke:#333,stroke-width:2px
    style K3 fill:#fcc,stroke:#333,stroke-width:2px
    style L fill:#ffc,stroke:#333,stroke-width:2px
    style M fill:#cff,stroke:#333,stroke-width:2px
    style N fill:#cff,stroke:#333,stroke-width:2px
```

## 智能体工作流程图

```mermaid
graph TD
    START[开始] -->|初始化| SYMPTOM[症状采集智能体\nsymptom_agent]
    SYMPTOM -->|should_continue| DECIDE1{是否继续?}
    DECIDE1 -->|否| END[结束]
    DECIDE1 -->|是| TRIAGE[分诊调度智能体\ntriage_agent]
    
    TRIAGE -->|route_serial_specialists| DECIDE2{选择专科智能体}
    DECIDE2 -->|心血管内科| CARDIO[心血管内科智能体\ncardiology_agent]
    DECIDE2 -->|呼吸内科| RESP[呼吸内科智能体\nrespiratory_agent]
    DECIDE2 -->|消化内科| GASTRO[消化内科智能体\ngastro_agent]
    DECIDE2 -->|无专科| FUSION[决策融合智能体\nfusion_agent]
    
    CARDIO -->|完成| MARK[标记专科完成节点\nmark_specialist_complete]
    RESP -->|完成| MARK
    GASTRO -->|完成| MARK
    
    MARK -->|route_serial_specialists| DECIDE3{还有专科?}
    DECIDE3 -->|是| DECIDE2
    DECIDE3 -->|否| FUSION
    
    FUSION -->|next_after_fusion| DECIDE4{下一步操作}
    DECIDE4 -->|需要更多症状| SYMPTOM
    DECIDE4 -->|需要重新分诊| TRIAGE
    DECIDE4 -->|需要医学知识| CPUBMED[CPubMed工具节点\n医学知识查询]
    DECIDE4 -->|完成| END
    
    CPUBMED -->|查询结果| FUSION

    style START fill:#f9f,stroke:#333,stroke-width:2px
    style SYMPTOM fill:#ccf,stroke:#333,stroke-width:2px
    style TRIAGE fill:#cfc,stroke:#333,stroke-width:2px
    style CARDIO fill:#fcc,stroke:#333,stroke-width:2px
    style RESP fill:#fcc,stroke:#333,stroke-width:2px
    style GASTRO fill:#fcc,stroke:#333,stroke-width:2px
    style MARK fill:#cff,stroke:#333,stroke-width:2px
    style FUSION fill:#ffc,stroke:#333,stroke-width:2px
    style CPUBMED fill:#cff,stroke:#333,stroke-width:2px
    style END fill:#f9f,stroke:#333,stroke-width:2px
    style DECIDE1 fill:#fff,stroke:#333,stroke-width:2px
    style DECIDE2 fill:#fff,stroke:#333,stroke-width:2px
    style DECIDE3 fill:#fff,stroke:#333,stroke-width:2px
    style DECIDE4 fill:#fff,stroke:#333,stroke-width:2px
```

## 智能体功能说明

### 1. 症状采集智能体 (symptom_agent)
- **功能**: 与用户进行多轮对话，收集详细症状信息
- **输入**: 用户的初始症状描述
- **输出**: 标准化的症状记录和患者主诉
- **特点**: 支持症状的补充和确认，将非结构化描述转换为结构化数据

### 2. 分诊调度智能体 (triage_agent)
- **功能**: 根据症状判断应就诊的科室
- **输入**: 标准化的症状记录
- **输出**: 推荐的科室列表和分诊理由
- **特点**: 结合Graph RAG提供的医学知识进行决策，支持多级分诊

### 3. 专科智能体

#### 3.1 心血管内科智能体 (cardiology_agent)
- **功能**: 处理心血管系统相关症状
- **输入**: 症状记录和分诊结果
- **输出**: 心血管疾病的初步诊断和建议
- **适用症状**: 胸痛、心悸、呼吸困难等

#### 3.2 呼吸内科智能体 (respiratory_agent)
- **功能**: 处理呼吸系统相关症状
- **输入**: 症状记录和分诊结果
- **输出**: 呼吸系统疾病的初步诊断和建议
- **适用症状**: 咳嗽、咳痰、鼻塞、咽痛等

#### 3.3 消化内科智能体 (gastro_agent)
- **功能**: 处理消化系统相关症状
- **输入**: 症状记录和分诊结果
- **输出**: 消化系统疾病的初步诊断和建议
- **适用症状**: 腹痛、腹泻、恶心、呕吐等

### 4. 决策融合智能体 (fusion_agent)
- **功能**: 整合各专科智能体的诊断结果，提供综合诊断
- **输入**: 各专科智能体的建议和CPubMed查询结果
- **输出**: 最终的综合诊断和治疗建议
- **特点**: 处理复杂的跨科室症状，结合医学知识验证诊断结果

### 5. CPubMed工具节点
- **功能**: 调用CPubMed-KG2.0工具查询相关医学知识
- **输入**: 专科建议和症状信息
- **输出**: 医学文献证据和相关知识
- **特点**: 为决策融合提供循证医学支持

### 6. 标记专科完成节点
- **功能**: 跟踪已处理的专科，管理工作流状态
- **输入**: 当前完成的专科信息
- **输出**: 更新的处理状态和下一专科信息
- **特点**: 确保所有推荐的专科都能被处理，避免重复处理

## 数据流程

1. **前端**：用户通过agent-chat-ui与系统交互，输入症状描述
2. **症状采集**：symptom_agent分析用户输入，收集详细症状信息
3. **分诊调度**：triage_agent根据症状确定推荐科室
4. **专科诊断**：按顺序调用相关专科智能体进行诊断
5. **状态跟踪**：mark_specialist_complete节点跟踪处理进度
6. **决策融合**：fusion_agent整合所有专科建议
7. **知识查询**：必要时调用CPubMed工具获取医学知识
8. **结果输出**：将最终诊断和建议返回给用户
9. **知识支持**：整个过程中Graph RAG系统提供医学知识支持

## 技术栈

- **前端**：Next.js、React
- **后端**：Python、LangGraph、FastAPI
- **数据处理**：CSV、LaTeX、数据预处理脚本
- **知识系统**：Graph RAG、医学知识图谱
- **部署**：Uvicorn、LangGraph Dev Server

## 系统特点

1. **模块化设计**：各智能体职责明确，可独立扩展
2. **串行执行**：按顺序处理多个专科智能体，确保全面诊断
3. **知识驱动**：Graph RAG系统提供医学知识支持
4. **循证医学**：CPubMed工具提供文献证据
5. **状态管理**：完整的工作流状态跟踪和管理
6. **可扩展性**：易于添加新的专科智能体和功能模块

## 扩展性

系统设计支持以下扩展：

- 添加新的专科智能体（如神经内科、内分泌科等）
- 集成更多医学知识源
- 增强前端用户体验
- 添加更多医学工具和功能模块
- 优化智能体之间的协作策略
