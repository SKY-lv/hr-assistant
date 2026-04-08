# HR Assistant Agent Skill

> AI-powered HR automation and talent management

## 功能

- **简历筛选** - 智能解析、关键词匹配、评分
- **面试安排** - 日程协调、邮件通知
- **入职流程** - 文档收集、合同生成
- **绩效分析** - KPI跟踪、报告生成
- **员工问答** - HR政策咨询机器人

## 使用场景

```
用户: 帮我筛选这批简历，找出符合Python开发要求的
Agent: [调用hr-assistant skill分析简历，输出排名]
```

## 工具函数

### `screen_resumes(resumes, requirements)`

简历筛选。

```python
{
    "requirements": {
        "skills": ["Python", "Django", "PostgreSQL"],
        "experience": "3+ years",
        "education": "Bachelor"
    }
}
```

返回匹配度排序的候选人列表。

### `schedule_interview(candidate, interviewers, duration)`

安排面试。

### `generate_onboarding_docs(employee_info)`

入职文档。

### `answer_hr_question(question)`

HR问答。

## 配置

```json
{
    "company": {
        "name": "Company Inc.",
        "policies": "./policies"
    },
    "notification": {
        "email": true,
        "calendar": true
    }
}
```

## 安装

```bash
clawhub install SKY-lv/hr-assistant
```

## License

MIT
