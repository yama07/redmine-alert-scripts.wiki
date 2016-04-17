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
