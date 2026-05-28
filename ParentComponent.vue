<script lang="ts">
    import Card from 'Card.vue'
    export default {
  components:{
    Card
  },
  data() {
    return {
      isHidden: true,
      Index:-1,
      img:'',
      name:'',
      opisanie:'',
      rezepts: [
        {
          name: 'Картошка по-деревенски',
          opisanie: "Хрустящие картофельные дольки, запеченые в духовке. Подаются горячими со свежей зеленью и соусом",
          img: 'k_korotoshka.jpg'
        },
        {
          name: 'Котлета куриная',
          opisanie: "Сочные нежные котлеты из куриного фарша. Блюдо сочетается с любым гарниром",
          img: 'k_kotleta.jpg'
        },
        {
          name: 'Стейк из лосося',
          opisanie: "Нежный стейк из ласося. Блюдо источает морской арамат. Идеально сочетается со свежими овощами.",
          img: 'k_losos.jpg'
        },
        {
          name: 'Осминог по-японски',
          opisanie: "Нежный осминог приготовлен по традиционному рецепту. Подается с соусом из водорослей",
          img: 'k_osminog.jpg'
        },
        
      ]
    }
  },
  methods: {
    openForm(rez, index){
      this.Index=index
      this.img=rez.img
      this.name=rez.name
      this.opisanie=rez.opisanie
      this.isHidden=false
    },
    redact() {
      if(this.Index!=-1){
        this.rezepts[this.Index].img=this.img
        this.rezepts[this.Index].name=this.name
        this.rezepts[this.Index].opisanie=this.opisanie
      }
      this.isHidden=true
      this.Index=-1
      this.img=''
      this.name=''
      this.opisanie=''
    }
  },
  computed: {
    countRez() {
      return this.rezepts.length;
    }
  }
}
</script>
    
<template>
    <header>
        <img class="imgGlav" src="viviska.jpg" alt="">
        <h1></h1>
    </header>

    <main><div class="container-fluid px-0">
      <div id="carouselExampleAutoplaying" class="carousel slide" data-bs-ride="carousel">
        <div class="carousel-indicators">
          <button type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide-to="0" class="active" aria-current="true" aria-label="Slide 1"></button>
          <button type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide-to="1" aria-label="Slide 2"></button>
          <button type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide-to="2" aria-label="Slide 3"></button>
          <button type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide-to="3" aria-label="Slide 3"></button>
          <button type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide-to="4" aria-label="Slide 3"></button>
          <button type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide-to="5" aria-label="Slide 3"></button>
        </div>
            <div class="carousel-inner">
              <div class="carousel-item active">
                <img src="g_krevetki.jpg" class="d-block w-100" alt="...">
                <div class="carousel-caption d-none d-md-block">
                  <h5>Креветки средиземноморской кухни</h5>
                  <p>Изысканное блюдо из тигровых креветок, приготовленное по особой технологии</p>
                </div>
              </div>
              <div class="carousel-item">
                <img src="g_makaroni.jpg" class="d-block w-100" alt="...">
                <div class="carousel-caption d-none d-md-block">
                  <h5>Макароны в томатно-сливочном соусе</h5>
                  <p>Раскошные макаронных изделия и.бархатистый соус</p>
                </div>  
              </div>
              <div class="carousel-item">
                <img src="g_pizza.jpg" class="d-block w-100" alt="...">
                <div class="carousel-caption d-none d-md-block">
                  <h5>Итальянская пицца</h5>
                  <p>Неаполетанская классика и вегетарианские шедевры</p>
                </div>
              </div>
              <div class="carousel-item">
                <img src="g_salat.jpg" class="d-block w-100" alt="...">
                <div class="carousel-caption d-none d-md-block">
                  <h5>Салат по-гречески</h5>
                  <p>Гармоничное сочетание хрустящих, сочных и нежных текстур. Прям тает во рту</p>
                </div>
              </div>
              <div class="carousel-item">
                <img src="g_sushiMnogo.jpg" class="d-block w-100" alt="...">
                <div class="carousel-caption d-none d-md-block">
                  <h5>Японские суши</h5>
                  <p>Эпоха древних самураев и жгучево имбиря позваляет почувствовать вкус креветок, красной рыбы и бархатистого риса</p>
                </div>
              </div>
              <div class="carousel-item">
                <img src="g_steik3.jpg" class="d-block w-100" alt="...">
                <div class="carousel-caption d-none d-md-block">
                  <h5>Шашлык по-грузински</h5>
                  <p>Переносимся в Грузию. Слышим запах баранины на костре и хрустящех лепешек.</p>
                </div>
              </div>
            </div>
            <button class="carousel-control-prev" type="button" data-bs-target="#carouselExampleAutoplaying" data-bs-slide="prev">
              <span class="carousel-control-prev-icon" aria-hidden="true"></span>
              <span class="visually-hidden">Предыдущий</span>
            </button>
            <button class="carousel-control-next" type="button" data-bs-target="#carouselExampleAutoplaying" data-bs-slide="next">
              <span class="carousel-control-next-icon" aria-hidden="true"></span>
              <span class="visually-hidden">Следующий</span>
            </button>
            <!-- с каруселью еще поработать -->
          </div>


          <div :class="{hidden: isHidden}">
            <div class="input-group mb-3">
                <span class="input-group-text">Изображение</span>
                <textarea  class="form-control" v-model="img"></textarea>
            </div> 
            <div class="input-group mb-3">
                <span class="input-group-text">Название</span>
                <textarea class="form-control" v-model="name"></textarea>
            </div>
            <div class="input-group mb-3">
                <span class="input-group-text">Описание</span>
                <textarea class="form-control" v-model="opisanie"></textarea>
            </div>
            <button @click="redact" type="button" class="btn btn-outline-primary">Готово!</button>
                            
        
          </div>



        <div class="row">
          <h2>Рецепты</h2>
          <h3>Количество рецептов: {{countRez}}</h3>
          <div class="row g-2">
            <div class="col-6 col-md-4 col-lg-3" v-for="(rez, index) in rezepts">
              <Card :rez="rez" :index="index" @edit="openForm" />
            </div>
            </div>
        </div>
      </div>
    </main>
</template>
    
<style scoped>
    .hidden {
      display: none;
    }
    .imgGlav{
      width: 100%;
      height: 250px;
    }
    #app {
    max-width: 1880px;
    padding: 0px;
    display: flex;
    justify-content: center;
    margin: 0 auto
    }

</style>