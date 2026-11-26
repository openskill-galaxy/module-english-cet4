# 英语四级备考 · OpenSkill Galaxy

OpenSkill Galaxy · **英语四级备考** 模块
面向准备大学英语四级考试的学生，提供词汇、语法、阅读理解、长篇阅读、翻译、写作、听力文本训练、模拟考试、错题复习和备考路线的静态学习模块。
本模块题库用于模拟练习。

[开始学习](https://openskill-galaxy.github.io/module-english-cet4/) · [学习路线](https://openskill-galaxy.github.io/module-english-cet4/?page=%2Froutes) · [题库练习](https://openskill-galaxy.github.io/module-english-cet4/?page=%2Fquestions) · [案例训练](https://openskill-galaxy.github.io/module-english-cet4/?page=%2Fcases) · [返回主站](https://openskill-galaxy.github.io/)

本模块当前公开 **3 门课、6 节讲义、24 道练习题、3 套试卷和 1 个案例**。打开课程页可进入本章练习。题库记录最近作答结果，并在到期时给出复习入口。案例可保留草稿、导出作品和收回他人评语。

## 题型说明

当前练习的题型、选项和解析见[题库](public/data/questions.json)。

## 本地开发

使用 Node.js 22。课程、讲义和题库位于 [public/data](public/data/)，编辑后先校验再构建。

```bash
npm ci
npm run dev
node scripts/validate-data.mjs
npm run build
npm run preview
```

`main` 分支更新后由 GitHub Actions 发布到 GitHub Pages。[模块维护说明](https://github.com/openskill-galaxy/openskill-galaxy-tools/blob/main/MODULE_WORKFLOW.md) · [发布核验](https://github.com/openskill-galaxy/openskill-galaxy-tools/blob/main/GITHUB_PAGES_DEPLOY_GUIDE.md)

[MIT 许可](https://opensource.org/license/mit)
