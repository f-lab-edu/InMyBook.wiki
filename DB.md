## DB 선정 이유
독서록 애플리케이션의 경우 단순한 구조를 갖고 있으면서 정형화된 데이터 모델을 가지고 있다. 책 정보와 개개인이 작성한 독서 기록 데이터에 대한 일관성과 무결성이 중요하다고 판단되며, 여러 사용자가 독서 기록을 공유하기 때문에 사용자 간 데이터 동기화가 중요하다. 

NoSQL의 경우 데이터 모델의 유연성과 확장성이 뛰어나다는 장점을 가지므로 구조가 복잡한 데이터에 적합하다. 그리고 데이터 일관성보다는 주로 가용성과 성능을 우선시하는 특징을 갖고 있다. 

이러한 점을 고려했을 때 트랜잭션 지원을 통해 데이터 정확성과 신뢰성을 보장하는 RDBMS 를 메인 DB로 사용하기에 더욱 적합하다고 생각된다. DB 복제와 같은 방법으로 수평적 확장 또한 지원하므로 성능 및 확장성 향상에도 열려있다. 

마지막으로 RDB에도 여러 종류의 DB가 있다. 그 중에서도 무료 오픈 소스이면서 가장 널리 사용되는 DB 중 하나로, 사용자 커뮤니티가 활발하고 참고할 레퍼런스가 많은 MySQL을 최종 선택하게 되었다.


Query
-------------
```
# findPostById
select
      p.title
    , p.content
    , p.reading_state
    , p.reading_start_date
    , p.reading_end_date
    , p.rating
    , p.public_yn
    , p.regist_date
    , p.update_date
    , p.member_id
    , p.book_id
    , p.post_uuid
    , b.isbn_no
    , b.book_name
    , b.book_details
    , b.author
    , b.publisher
    , b.book_thumb_url
    , a.file_name
    , a.org_file_name
    , a.file_ext
    , a.file_data
    , a.file_size
from post p, book b, attach a
where p.book_id = b.book_id
    and b.book_id = a.book_id
    and p.post_uuid = #{postUuid};

# save
insert into post (
        title
      , content
      , reading_state
      , reading_start_date
      , reading_end_date
      , rating
      , public_yn
      , regist_date
      , update_date
      , member_id
      , book_id
      , post_uuid
) value (
      #{title}
    , #{content}
    , #{reading_state}
    , #{reading_start_date}
    , #{reading_end_date}
    , #{rating}
    , #{public_yn}
    , #{regist_date}
    , #{update_date}
    , #{member_id}
    , #{book_id}
    , #{post_uuid}
);

insert into book (
      isbn_no
    , book_name
    , book_details
    , author
    , publisher
    , book_thumb_url
) value (
      #{isbn_no}
    , #{book_name}
    , #{book_details}
    , #{author}
    , #{publisher}
    , #{book_thumb_url}    
);

insert into attach (
      file_name
    , org_file_name
    , file_ext
    , file_data
    , file_size
    , book_id
) value (
      #{file_name}
    , #{org_file_name}
    , #{file_ext}
    , #{file_data}
    , #{file_size}
    , #{book_id}
);
```  