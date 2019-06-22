```
CREATE TABLE tb_article (
  `id` int(11) NOT NULL COMMENT 'ID' AUTO_INCREMENT,
  `title` varchar(256) NOT NULL COMMENT '제목',
  `content` varchar(4000) NOT NULL COMMENT '내용',
  `date` date NOT NULL comment '수정 시간',
  `author` varchar(64) comment '작성자',
  `tags` varchar(512) comment '태그'
  PRIMARY KEY(id)
) COMMENT='블로그 글';
```