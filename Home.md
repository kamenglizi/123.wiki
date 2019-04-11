
测试环境地址：lzminibeta.leadscar.cn
# 1、接口名称：文章列表
请求地址: http://test.qas.com/index.php/news /index?user_id=1&page=1


请求参数:user_id 

请求方法：get

返回内容：

{
  "code": "200",
  "msg": "操作成功",
  "data": {
    "list": [
      {
        "news_id": 3,
        "news_type": "9",
        "title": "测试",
        "add_time": "2016-11-25 15:10:17",
        "description": "事大法师打发撒的发阿斯顿发撒旦法...",
        "cate_id2": null,
        "cate": [
          {
            "cate_id": 16,
            "cate_name": "宝马"
          }
        ]
      },
      {
        "news_id": 2,
        "news_type": "9",
        "title": "卡盟团购底价出击等你来抢",
        "add_time": "2016-11-28 09:40:12",
        "description": "<table align=\"center...",
        "cate_id2": 16,
        "cate": [
          
        ]
      }
    ],
    "hasMore": false,
    "page": 2,
    "total": 2
  }
}
