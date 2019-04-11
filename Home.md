Welcome to the 123 wiki!
测试环境地址：lzminibeta.leadscar.cn
1、接口名称：文章列表
请求地址: http://test.qas.com/index.php/news /index?user_id=1&page=1
请求参数:user_id 
请求方法：get
返回内容：{
  "code": "200",
  "msg": "操作成功",
  "data": {
    "list": [
      {
        "news_id": 3,
        "news_type": "9",
        "title": "测试",
        "add_time": "2016-11-25 15:10:17",
        "description": "<p>事大法师打发撒的发阿斯顿发撒旦法<...",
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
2、接口名称：文章添加
请求地址：news/add
请求参数：http://test.qas.com/index.php/news/add?user_id=1&news_type=9&title=你好我想问个问题&cars[]=1&cars[]=2
请求方法：post
{
  "meta": {
    "code": 200,
    "message": "添加成功"
  },
  "data": 1
}
3.接口名称：文章详情
请求地址：news/detail
请求参数：id
请求方法：get

{
  "meta": {
    "code": 200,
    "message": "获取成功"
  },
  "data": {
    "news_id": 1227,
    "news_type": "9",
    "title": "10万适合买什么车，求推荐",
    "description": "10万适合买什么车",
    "add_time": "2019-04-04 10:13:12"
  }
}
4.文章点赞
请求地址：http://test.qas.com /index.php/zan/index?openid=1&qa_mem_id=1&qa_id=1&article_type=1
请求方法：get
请求参数：
{
  "meta": {
    "code": 200,
    "message": "获取成功"
  },
  "data": 1
}
5.回答点赞
请求地址：http://test.qas.com /index.php/zan/index?openid=1&qa_mem_id=1&qa_id=1&article_type=2
请求方法：get
请求参数：
{
  "meta": {
    "code": 200,
    "message": "获取成功"
  },
  "data": 1
}

6.评论点赞
请求地址：http://test.qas.com/index.php/zan/index?openid=1&qa_mem_id=1&qa_id=1&article_type=3
请求方法：get


{
  "meta": {
    "code": 200,
    "message": "获取成功"
  },
  "data": 1
}
7.普通用户获得的赞列表
http://test.qas.com/index.php/zan/list?user_id=70
请求方法：get
请求参数：

{
  "code": 200,
  "msg": "返回成功",
  "data": [
    {
      "mem_name": "15633678556",
      "content": "评论内容",
      "add_time": "2019-04-08 13:58:26",
      "qa_id": 1,
      "pid": 1,
      "headimgurl": "http://thirdwx.qlogo.cn/mmopen/vi_32/Q0j4TwGTfTKtnOiclammCendgFOLsMXWibA3wgQtpccrvNSstNAzJ2iaRIubLkSicuoBPz3dhKSAMia66Io67o3XvIg/132"
    }
  ]
}
8.文章、问答收藏 
http://test.qas.com/index.php/cang/add?user_id=1&qa_mem_id=1&qa_id=1&article_type
=1
请求方法：get
请求参数：article_type 1文章 2问答
{
    "code": 200,
    "msg": "返回成功",
    "data": 1
}
9.取消收藏（文章、问答）
http://test.qas.com/index.php/cang/cancel?user_id=1&qa_id=1&article_type=1
请求方法：get
请求参数：article_type   1文章 2问答
   {
  "code": "200",
  "msg": "操作成功",
  "data": 1
}
10.我收藏的文章列表
http://test.qas.com/cang/artlist?user_id=1&page=1
  {
  "code": "200",
  "msg": "操作成功",
  "data": {
    "0": {
      "cate": [
        
      ]
    },
    "list": [
      {
        "title": "卡盟团购底价出击等你来抢",
        "description": "<table align=\"center...",
        "add_time": "2016-11-28 09:40:12",
        "news_id": 2,
        "discuss_num": ""
      }
    ],
    "hasMore": false,
    "page": 2,
    "total": 1
  }
}
11.我收藏的问答列表
请求地址http://test.qas.com/index.php/cang/tabList?user_id=1&page=1
请求方法：get
请求参数：

{
  "code": "200",
  "msg": "操作成功",
  "data": {
    "list": [
      {
        "title": "test",
        "content": "123!",
        "comment": "tc111111111",
        "add_time": "2019-04-08 10:06:04",
        "qa_id": 1,
        "comment_counts": 2,
        "cate": [
          {
            "cate_id": 16,
            "cate_name": "宝马"
          }
        ]
      }
    ],
    "hasMore": false,
    "page": 2,
    "total": 1
  }
}
12.取消点赞
参数：article_type 1文章  2问答 3评论
请求地址：http://test.qas.com/index.php/cang/cancelZan?openid=1 &qa_id=1&article_type=1

{
  "code": "200",
  "msg": "操作成功!",
  "data": 1
}
13.添加关注
请求地址：http://test.qas.com/index.php/notice/add?user_id=1&to_mem_id=2
user_id 关注用户
to_mem_id 被关注用户
{
  "code": "200",
  "msg": "操作成功",
  "data": 1
}
14.取消关注
请求地址：http://test.qas.com/notice/cancel?user_id=1&to_mem_id=1
User_id 关注用户
To_mem_id 被关注用户
{
  "code": "200",
  "msg": "操作成功",
  "data": 1
}
15.批量关注
http://test.qas.com/index.php/notice/adds?user_id=1&to_mem_id[]=3&to_mem_id[]=4
user_id  关注的人id
to_mem_id 数组  被关注的人id
返回结果
{
  "code": "200",
  "msg": "操作成功",
  "data": [
    {
      "mem_id": "1",
      "to_mem_id": "3",
      "add_time": "2019-04-10 13:52:26",
      "ip": "127.0.0.1",
      "notice_id": "5"
    },
    {
      "mem_id": "1",
      "to_mem_id": "4",
      "add_time": "2019-04-10 13:52:26",
      "ip": "127.0.0.1",
      "notice_id": "6"
    }
  ]
}
16.我的关注列表
请求地址：http://test.qas.com/index.php/notice/myNotice?user_id=1
请求方法：get
请求参数:user_id  用户id
{
  "code": "200",
  "msg": "操作成功",
  "data": {
    "list": [
      {
        "mem_name": "15633678556",
        "mem_info": "22",
        "mem_id": 2,
        "headimgurl": "http://thirdwx.qlogo.cn/mmopen/vi_32/Q0j4TwGTfTJ0Yf4GliafTT9reQYUia4GYPgAuA96xrlquROYLDndBXA8YQoQ1PI13qHTdibU7Tszt30iaXbev3Y7iaQ/132",
        "score": 0,
        "fans_num": 0,
        "answer_num": 0
      }
    ],
    "hasMore": false,
    "page": 2,
    "total": 1
  }
}
17 我的粉丝列表
请求地址：http://test.qas.com/index.php/notice/myFans?user_id=2&page=1
请求参数：user_id=2
		  Page=1
请求方法：get
{
  "code": "200",
  "msg": "操作成功",
  "data": {
    "list": [
      {
        "mem_name": "13901086311",
        "mem_info": "1111",
        "mem_id": 1,
        "headimgurl": "http://thirdwx.qlogo.cn/mmopen/vi_32/Q0j4TwGTfTL3llotQibiaFvVZCfT1fNibuqdXKcicfhib32Clm6e6IIv5bmsoupiaSHiaWUBLbLNloMTKYcjicbicCtibupA/132"
      }
    ],
    "hasMore": false,
    "page": 2,
    "total": 1
  }
}
18.添加评价
请求地址：http://test.qas.com/evluate/add?user_id=1&qa_id=1&to_mem_id=2&score=5&remark=333
请求参数：
User_id  当前用户id
Qa_id    问题的id
To_mem_id 被评价人的id
Score  得分
Remark  备注
返回
{
  "code": "200",
  "msg": "操作成功",
  "data": "4"
}
19.评价详情
请求地址：http://test.qas.com/evluate/detail?id=1
请求参数 id
返回  {
  "code": "200",
  "msg": "操作成功",
  "data": {
    "evaluate_id": 1,
    "qa_id": 1,
    "mem_id": 1,
    "to_mem_id": 2,
    "score": 5,
    "remark": "333",
    "add_time": "2019-04-11 10:27:35",
    "ip": "127.0.0.1"
  }
}
20.我的评价列表
请求地址：http://test.qas.com/evluate/getEvaluate?user_id=1
请求方法：get
请求参数：user_id
{
  "code": "200",
  "msg": "操作成功",
  "data": {
    "list": [
      {
        "title": "test",
        "score": 5,
        "add_time": "2019-04-11 10:27:35",
        "qa_id": 1,
        "headimgurl": "http://thirdwx.qlogo.cn/mmopen/vi_32/Q0j4TwGTfTL3llotQibiaFvVZCfT1fNibuqdXKcicfhib32Clm6e6IIv5bmsoupiaSHiaWUBLbLNloMTKYcjicbicCtibupA/132",
        "true_name": "张志俭",
        "to_name": "测试",
        "remark": "333"
      }
    ],
    "hasMore": false,
    "page": 2,
    "total": 4
  }
}
21.答者获得的评价列表
http://test.qas.com/evluate/getEvaluate?user_id=2
请求方法 get
{
  "code": "200",
  "msg": "操作成功",
  "data": {
    "list": [
      {
        "title": "test",
        "score": 5,
        "add_time": "2019-04-11 10:27:35",
        "qa_id": 1,
        "headimgurl": "http://thirdwx.qlogo.cn/mmopen/vi_32/Q0j4TwGTfTL3llotQibiaFvVZCfT1fNibuqdXKcicfhib32Clm6e6IIv5bmsoupiaSHiaWUBLbLNloMTKYcjicbicCtibupA/132",
        "true_name": "张志俭",
        "to_name": "测试",
        "remark": "333"
      },
    
    ],
    "hasMore": false,
    "page": 2,
    "total": 4
  }
}
