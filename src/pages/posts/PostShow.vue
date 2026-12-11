<script setup>
import { onBeforeMount, ref } from 'vue';
import myAxios from '../../api/myAxios';
import { useRoute } from 'vue-router';
import { dateFormatToYYYYMMDDHHmm } from '../../utils/dateFommater';
import loadFailedImg from '../../assets/common/load-failed.png';


// useRoute() : 현재 활성화 된 라우트 정보를 가져올 때 사용
// useRouter() : 페이지 이동과 같은 네비게이션을 제어할 때 사용
// --------------------------------------
// router : 페이지 전환, 이동에 관련된 객체
// route : 접속한 페이지의 패스 정보, 세그먼트 파라미터, 도메인 등 메타 데이터의 정보
const route = useRoute();

// 데이터 형태가 객체일 때 초기화를 null로 해줌
const post = ref(null);

// 백엔드에서 받아오는 처리가 마운트 되기 전 딱 한 번만 실행됨 -> 함수로 따로 빼지 않고 사용
// 경우에 따라 사용법이 달라짐
onBeforeMount(async () => {
  try {
    // params.id -> router.js에서 선언한 :id
    const id = route.params.id;
    const response = await myAxios.get(`/api/posts/${id}`);
    post.value = response.data.payload;
  } catch (error) {
    console.error(error);
  }
})

// Component를 생성할 때의 흐름(코드)
// 1. 해당 컴포넌트의 script를 먼저 읽고 준비한다.
// 2. mount를 하기 위한 template을 먼저 읽고 mount할 준비를 한다.
//    2-1. 'onBeforeMount()' 라이프 사이클 훅이 있다면, 해당 훅을 실행한다.(없으면 그냥 통과)
// 3. 해당 template을 mount 한다.

const handleLoadImageError = (e)=>{
  e.target.onerror = null; // 대체 이미지도 실패할 경우 무한루프 방지 처리
  e.target.src = loadFailedImg; // 대체 이미지 삽입
}
</script>

<template>
  <main class="page">
    <article v-if="post" class="post-detail">
      <div class="post-image">
        <img 
        :src="post.image || loadFailedImg" 
        alt="게시글 이미지"
        @error="handleLoadImageError">
      </div>
      <div class="post-body">
        <div class="post-meta">
          <div class="author-box">
            <img :src="post.author.profile" alt="" class="avatar">
            <div>
              <span class="post-author">{{ post.author.nickname }}</span>
              <span class="post-data">{{ dateFormatToYYYYMMDDHHmm(post.createdAt) }}</span>
            </div>
          </div>
          <div class="post-actions">
            <div class="like">
              <button class="btn btn-icon">
                <span class="icon" :class="post.liked ? 'icon-heart' : 'icon-heart-outline'"></span>
              </button>
              <span>{{ post.likeCount }}</span>
            </div>

            <!-- TODO : 로그인 구현 후 유저의 권한에 따라 출력 여부 수정 작업 진행할 것-->
            <button class="btn btn-icon">
              <span class="icon icon-trash"></span>
            </button>
          </div>
        </div>
        <p class="post-content">
          <!-- TODO : 코멘트 추가 후 구현하기 -->
          {{ post.content }}
        </p>
      </div>
    </article>    
  </main>
</template>

<style scoped>
.post-detail {
  display: grid;
  gap: var(--space-4);
}
.post-body {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}
.post-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-3);
}
.post-author {
  font-weight: 700;
  margin-right: var(--space-2);
}
.post-date {
  font-size: var(--font-size-small);
  color: var(--color-text-sub);
}
.post-actions {
  display: flex;
  align-items: center;
  gap: var(--space-2);
}
.post-content {
  margin: 0;
  white-space: pre-wrap;
}
.like {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
  font-weight: 700;
}
.like-on {
  color: var(--color-accent);
}
.author-box {
  display: flex;
  align-items: center;
  gap: var(--space-3);
}

/* 화면 폭 768px 이상 */
@media (min-width: 768px) {
  .post-detail {
    grid-template-columns: 1fr 1fr;
    align-items: start;
    gap: var(--space-5);
  }
}
</style>
