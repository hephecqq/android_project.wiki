ListView是一种用来显示多个可滑动项（Item）列表的ViewGroup
需要使用Adapter将集合数据和每一个Item所对应的布局动态适配到ListView中显示
显示列表:listView.setAdapter(adapter)
ArrayAdapter:显示最简单的列表 List<String>或者String[]
SimpleAdapter：显示复杂的列表 集合数据必须是：List<Map<String,Object>>类型
BaseAdapter:显示复杂的列表 集合数据可以是List<Xxx>
SimpleCursorAdapter:显示复杂的列表 集合数据是数据库查询结果集



