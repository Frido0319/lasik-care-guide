# 近视手术女生注意事项

一个面向女性用户的近视手术（LASIK 等）术前、术中与术后护理注意事项单页应用。页面包含术前准备、手术当天流程、术后恢复、日常护理与复查提醒等模块，采用响应式设计，可在手机与桌面端浏览。

## 在线访问

GitHub Pages 部署地址：https://Frido0319.github.io/lasik-care-guide/

## 部署方式

本仓库通过 GitHub Pages 部署，source 指向 `main` 分支根目录。

```bash
# 首次推送并创建远端仓库
gh repo create lasik-care-guide --public --source . --remote origin --push

# 启用 GitHub Pages（source 指向 main 分支根目录）
gh api -X POST repos/Frido0319/lasik-care-guide/pages \
  -f "source[branch]=main" -f "source[path]=/" --silent
```

之后每次推送到 `main` 分支，GitHub Pages 会自动重新构建部署。

## 免责声明

本页面内容仅供参考与科普，不构成医疗建议。近视手术属于医疗行为，请在正规医疗机构经专业医生全面评估后，遵循医嘱进行术前准备与术后护理。如有任何不适，请及时就医。

## 本地预览

直接打开 `index.html` 即可在浏览器中预览。
