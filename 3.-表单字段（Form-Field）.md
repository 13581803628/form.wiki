此页面描述和演示表单插件的的 `fieldValue` 和 `fieldSerialize` 方法。

### **fieldValue**

`fieldValue`允许你检索字段的当前值。例如，要使用 `id` 为 `myForm` 的形式检索密码字段的值，你可以写代码：
```Javascript
    var pwd = $('#myForm :password').fieldValue()[0];
```
此方法总是返回一个数组。如果无有效值，则数组将为空，否则将包含一个或多个值。

### **fieldSerialize**
`fieldSerialize`可以将表单的一个子集序列化成一个查询字符串。当你只需要处理某些字段时，这很有用。例如，仅序列化你写入表单的文本输入：
```Javascript
    var queryString = $('#myForm :text').fieldSerialize();
```

相关参考[http://www.w3.org/TR/html4/interact/forms.html#successful-controls](http://www.w3.org/TR/html4/interact/forms.html#successful-controls)

默认情况下，`fieldValue` 和 `fieldSerialize` 只对“successful controls”有效。这意味着如果在未选中的复选框上运行以下代码，则结果将为空数组。
```Javascript
// 如果复选框没有被选中，则`value`值为空 
var value = $('#myUncheckedCheckbox').fieldValue(); 
// value.length == 0 
```
但是，如果你真的想知道checkbox元素的“值”，即使未选中，也可以这样写：
```Javascript
// 即使复选框没有被选中，`value`也会持有的复选框值
var value = $('#myUncheckedCheckbox').fieldValue(false); 
// value.length == 1 
```