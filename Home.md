# メモ

```js
// #LINE から始まるカスタムフィールドを罫線として表示
$(function(){
  var setLineElem_newIssue = function() {
    var lineElem = $("p label span:contains('#LINE')").parents('p');
    var newElem = $('<hr style="width: 50%;">');
    lineElem.after(newElem).remove();
  };
  var setLineElem_issue = function() {
    var lineElem = $("table tr th:contains('#LINE')");
    lineElem.
    var newElem = $('<hr style="width: 100%;">');
    lineElem.after(newElem).remove();
  };

  var setLineElem = function() {
    setLineElem_newIssue();
    setLineElem_issue();
  };

  setLineElem();

  var _replaceIssueFormWith = replaceIssueFormWith;
  replaceIssueFormWith = function(html){
    _replaceIssueFormWith(html);
    setLineElem();
  };
});
```

```js
// #LINE から始まるカスタムフィールドを罫線として表示
$(function(){
  var setLineElem = function() {
    $("table tr th:contains('#LINE')").each(function(i, elem){
      console.log(i + ': ' + $(elem).text());
      var line_class = $(elem).attr('class');
      $('.' + line_class).html('<hr style="width: 80%;"/>');
    });
  };

  setLineElem();

  var _replaceIssueFormWith = replaceIssueFormWith;
  replaceIssueFormWith = function(html){
    _replaceIssueFormWith(html);
    setLineElem();
  };
});
```



```js
// チケット閲覧時に区切り線を追加
$(function(){
  var setLineElem = function() {
    var targetElem = $("table tr th:contains('で本障害が発生するか')").parents('
tr');
    targetElem.before('<tr><td colspan="4"><hr style="width: 90%;"/></td></tr>')
;
  };
  setLineElem();

  var _replaceIssueFormWith = replaceIssueFormWith;
  replaceIssueFormWith = function(html){
      _replaceIssueFormWith(html);
      setLineElem();
  };
});

// チケット発行／変更時に区切り線を追加
$(function(){
  var setLineElem_newIssue = function() {
    $("p label span:contains('で本障害が発生するか')").each(function(){
      console.log($(this).text());
      var key = $(this).text().match(/^(.+)で本障害が発生するか$/)[1];
      var leftcontent = $(this).parents('.splitcontentleft');
      conlose.log()leftcontent;
    });
  };
  setLineElem_newIssue();

  var _replaceIssueFormWith = replaceIssueFormWith;
  replaceIssueFormWith = function(html){
      _replaceIssueFormWith(html);
      setLineElem_newIssue();
  };
});
```