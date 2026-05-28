<script>
    export default {
        props: {
            rez: Object,
            index: Number
        },
        
    }
    </script>
    
    <template>
    <div class="card w-100 h-100">
        <img :src="rez.img" class="card-img-top" alt="...">
        <div class="card-body">
            <h4 class="card-title">{{ rez.name }}</h4>
            <p class="card-text">{{ rez.opisanie }}</p>
            <button type="button" class="btn btn-secondary" @click="$emit('edit', rez, index)">Редактировать</button>
        </div>
    </div>
    </template>

<style>
    
</style>