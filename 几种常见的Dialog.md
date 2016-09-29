``1.确认对话框
2.单选按钮对话框
3.多选按钮对话框
4.列表对话框``
要创建一个AlertDialog,就要用到AlertDialog.Builder中的create()方法
setTitle
setIcon
setMessage
setView
setItems
setMultiChoicItems
setSingleChoiceButton
setPositiveButton
setNeutralButton
setNegativeButton
**确认对话框**
初始化点击事件
initEvent()
onClick(){
}
showDialog(){
 //显示确认对话框
//创建Dialog
AlertDialog.Builder builder=new AlertDialog().builder(this);
builder.setTitle("title");
builder.setIcon(R.drawable.ic)
builder.setNegativeButton("取消");
builder.setPositiveButton("确定");
//显示
AlertDialog dialog=builder.create();
dialog.show();//显示对话框

}
//***********************************************
单选对话框
String[] single_list={"男","女"}
builder.setSingleChoiceItems(sigle_list,0,new DialogInterface.onClick(){

})
//多选按钮对话框
builder.setMultiChoiceItems();
//列表对话框
builder.setItems(数组);

//自定义对话框

