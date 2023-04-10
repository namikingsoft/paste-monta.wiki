# Setting Example
<img width="496" alt="2017-03-21 1 25 29" src="https://cloud.githubusercontent.com/assets/3187220/24109906/6ee62aa0-0dd5-11e7-9aa0-b18e71e44ad6.png">

## GitHub

### Hide Star

#### Paste Monta Selectors
```
<github.com>
.social-count
```

#### Override Style Sheet
```
<github.com>
.pinned-repo-meta.muted-link,
.muted-link { display: none; }
.social-count { width: 65px; }
```

### Hide Reaction

#### Paste Monta Selectors
```
<github.com>
.pr-review-reactions
.edit-comment-hide [class="d-flex"]
```

#### Override Style Sheet
```
<github.com>
.comment-reactions { height: 37px; }
.comment-reactions .reaction-popover-container { display: none; }
```

## Twitter

#### Paste Monta Selectors
```
<twitter.com>
.count.new-count,
.wtf-module.js-wtf-module,
.ProfileTweet-actionCount {
  display: none !important;
}
```

## Qiita::Team

#### Paste Monta Selectors
```
<.qiita.com>
.teamArticle_header_count
.reaction_contents
.teamSidebarContainer_likesSection_list
.teamSidebarContainer_likesUsers
```

#### Override Style Sheet
```
<.qiita.com>
.teamItems_element_stats .teamItems_element_count:nth-child(2),
.teamRecordList_listElement_lgtmsCount { display: none; }
.teamArticle_header_action:nth-child(1) .teamArticle_header_count,
.teamArticle_header_action:nth-child(2) .teamArticle_header_count
 { display: inline-block; min-width: 50px; }
.reaction_contents { min-height: 80px !important; }
```

## Slack

### Display reaction on click

#### Override Style Sheet
```
<.slack.com>
.c-reaction_bar {
  display: none;
}
.c-reaction_bar .c-reaction {
  background-color: #fff;
}
.c-reaction_bar:hover,
.c-message__content:active .c-reaction_bar { display: block; }

.rxn_panel {
  display: none;
  position: absolute;
  top: -25px;
  left: 0;
  width: 100%;
  height: 36px;
  z-index: 2;
}
.rxn_panel .rxn {
  background-color: #fff;
}
.rxn_panel:hover,
.message_content:active .rxn_panel { display: block; }
.message_content { position: relative; }
.reply_bar { z-index: 1; }
```