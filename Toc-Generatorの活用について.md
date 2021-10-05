目次を修正したい場合、下記のように修正する。  
修正すると、プルリクエストを作ったタイミングでGithubActionsが実行され、プルリクエストが生成される。  
サンプル：
- https://github.com/mabubu0203/Curriculum-Vitae/pull/11
- https://github.com/mabubu0203/Curriculum-Vitae/pull/12

変更前
```markdown
# 職務経歴書

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
<!-- param::title::**目次**:: -->
〜〜〜〜〜
<!-- END doctoc generated TOC please keep comment here to allow auto update -->
```

変更後
```markdown
# 職務経歴書

<!-- START doctoc -->
<!-- param::title::**目次**:: -->
<!-- END doctoc -->
```