# Setting Example

## GitHub

#### Paste Monta Selectors
```
<github.com>
.social-count
```

#### Override Style Sheet
```
<github.com>
.pinned-repo-meta.muted-link,
.muted-link.tooltipped.tooltipped-s { display: none; }
```

## Twitter

#### Paste Monta Selectors
```
<twitter.com>
.ProfileTweet-actionList
```

## Qiita::Team

#### Paste Monta Selectors
```
<.qiita.com>
.teamArticle_header_action:nth-child(1)
.teamArticle_header_count
.reaction_contents
.teamSidebarContainer_likesSection_list
.teamSidebarContainer_likesUsers
```

#### Override Style Sheet
```
<.qiita.com>
.teamItems_element_stats .teamItems_element_count:nth-child(2),
.teamRecordList_listElement_lgtmsCount {
  display: none;
}
.teamArticle_header_action:nth-child(1) .teamArticle_header_count {
  display: inline-block; min-width: 50px;
}
.reaction_contents { min-height: 80px !important; }
```