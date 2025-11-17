<script>
export default {
    name: 'ProductCard',
    props: {
        products: {
            type: Array
        }
    }
}
</script>
<template>
    <ul class="images-list flex flex-wrap list-style-none w-full gap-0 md:!gap-[38px] md:!pt-[10px]">
        <li v-for="product in products" :key="product.id" class="images-list-items w-1/2 md:w-[267px] !p-0">
            <a :href="product.thumbnail" target="_blank" class="bg-transparent !p-0" id="product-thumbnail">
                <div class="image-wrapper-class w-full object-cover h-auto pb-0 md:!h-0 md:overflow-hidden md:block md:!pb-[100%] md:max-w-[267px] group">
                    <img class="image-container-1 md:h-auto md:w-full md:group-hover:hidden" :src="product.images[0]" :alt="product.title">
                    <img v-if="product.images.length > 1" class="image-container-2 hidden md:group-hover:block md:group-hover:w-full md:group-hover:h-auto" :src="product.images[1]"
                        :alt="product.title">
                    <img v-else class="image-container-2 hidden md:group-hover:block md:group-hover:w-full md:group-hover:h-auto" :src="product.images[0]" :alt="product.title">
                </div>
            </a>
            <p class="product-title text-center !font-['Space_Mono'] leading-[1.5] tracking-[0.025em] text-[#494949] text-[12px] w-full md:!tracking-normal md:!text-[15px]">{{ product.title }}</p>
            <p class="product-price text-center !font-['Space_Mono'] leading-[1.5] tracking-[0.025em] text-[#494949] text-[12px] w-full md:!tracking-normal md:!text-[15px]">{{ `$${product.price}` }}</p>
        </li>
    </ul>
</template>