<script>
import ProductCard from './ProductCard.vue';
import debounce from 'debounce';
export default {
  data() {
    return {
      products: [],
      originalProducts: [],
      searchQuery: '',
      debouncedSearchFn: null,
      selectedOptions: 'default',
      totalProducts: 0,
      productsPerPage: 16,
      isVisible: false,
      categories: [],
      showCategories: false,
      showFilterSidebar: false,
      debounceTimer: null,
      selectedCategory: '',
      categoryCounts: {},
      currentPage: 1,
      showMobileSortPopup: false,
      sortOptions: [
        { value: 'default', label: 'Featured' },
        { value: 'price-asc', label: 'Price: Low to High' },
        { value: 'price-desc', label: 'Price: High to Low' },
        { value: 'title-asc', label: 'Alphabetically: A to Z' },
        { value: 'title-desc', label: 'Alphabetically: Z to A' }
      ]
    }
  },
  components: {
    ProductCard
  },
  methods: {
    async fetchData(page) {
      try {
        this.searchQuery = '';
        const skip = this.skipProducts(page || 1);

        if (!this.selectedCategory && this.selectedOptions === 'default') {
          const response = await fetch(`https://dummyjson.com/products?limit=${this.productsPerPage}&skip=${skip}`);

          if (!response.ok) {
            throw new Error('No response found');
          }

          const result = await response.json();
          this.products = result.products
          this.totalProducts = result.total;
          this.originalProducts = [...this.products];
          return this.products;
        } else if (this.selectedCategory) {
          await this.sortProducts(this.selectedCategory, skip);
          this.originalProducts = [...this.products];
          return this.products;
        } else {
          const response = await fetch(`https://dummyjson.com/products?limit=${this.productsPerPage}&skip=${skip}`);
          if (!response.ok) throw new Error('No response found');
          const result = await response.json();
          this.products = result.products;
          this.totalProducts = result.total;
          this.originalProducts = [...this.products];
          return this.products;
        }
      } catch (error) {
        console.error(error.message);
      }
    },

    async searchProducts(query, page = 1) {
      if (!query) {
        this.currentPage = 1;
        await this.fetchData();
        return;
      } else {
        if (query.trim().length !== 0) {
          try {
            this.selectedOptions = 'default';
            this.selectedCategory = '';
            const skip = this.skipProducts(page);
            const response = await fetch(`https://dummyjson.com/products/search?q=${query}&limit=${this.productsPerPage}&skip=${skip}`);
            if (!response.ok) {
              throw new Error('No response found.');
            }
            const result = await response.json();
            this.products = result.products;
            this.totalProducts = result.total;
          } catch (error) {
            console.error(error.message);
          }
        }
      }
    },

    async onSortChange() {
      this.currentPage = 1;
      const skip = this.skipProducts(this.currentPage);
      await this.sortProducts(this.selectedCategory, skip, this.searchQuery);
    },

    async sortProducts(category, skip, search) {
      this.currentPage = this.currentPage || 1;
      skip = skip !== undefined ? skip : this.skipProducts(this.currentPage);

      const baseURL = 'https://dummyjson.com/products';
      const params = new URLSearchParams({
        limit: this.productsPerPage,
        skip
      });

      let url = baseURL;

      if (category) {
        url += `/category/${category}`;
      } else if (search) {
        url += `/search`;
        params.set('q', search);
      }

      const [sortField, sortOrder] = this.selectedOptions.split('-');
      if (sortField && sortField !== 'default') {
        params.set('sortBy', sortField);
        if (sortOrder) {
          params.set('order', sortOrder);
        }
      }

      const fullUrl = `${url}?${params.toString()}`;

      try {
        const response = await fetch(fullUrl);
        if (!response.ok) throw new Error('No response found.');
        const result = await response.json();
        this.products = result.products;
        this.totalProducts = result.total;
      } catch (error) {
        console.error(error.message);
      }
    }
    ,

    scrollToTop() {
      window.scrollTo({
        top: 0,
        behavior: 'smooth'
      });
    },

    returnToTop() {
      this.isVisible = window.scrollY > 100;
    },

    async getCategoriesList() {
      try {
        const response = await fetch('https://dummyjson.com/products/category-list');
        if (!response.ok) {
          throw new Error('No response found.');
        }
        const result = await response.json();
        this.categories = result;
        this.showCategories = !this.showCategories;
        const counts = {};
        await Promise.all(result.map(async (cat) => {
          const total = await this.getProductsByCategoryTotal(cat);
          counts[cat] = total || 0;
        }));
        this.categoryCounts = counts;
      } catch (error) {
        console.error(error.message);
      }
    },

    async fetchProductsByCategory(category, skip) {
      try {
        const response = await fetch(`https://dummyjson.com/products/category/${category}?limit=${this.productsPerPage}&skip=${skip}`);
        if (!response.ok) {
          throw new Error('No response found.');
        }
        return response;
      } catch (error) {
        return null;
      }
    },

    async getProductsByCategoryTotal(category) {
      try {
        const response = await this.fetchProductsByCategory(category, 0);
        if (!response.ok) {
          throw new Error('No response found.');
        }
        const result = await response.json();
        return result.total;
      } catch (error) {
        console.error(error.message);
        return 0;
      }
    },

    async onCategoryChange() {
      this.currentPage = 1;
      await this.fetchData();
    },

    async changePage(page) {
      this.currentPage = page;
      this.scrollToTop();
      const skip = this.skipProducts(this.currentPage);
      if (this.searchQuery || this.selectedOptions !== 'default') {
        await this.sortProducts(this.selectedCategory, skip, this.searchQuery);
      }
      else if (this.selectedCategory) {
        await this.sortProducts(this.selectedCategory, skip)
      }
      else {
        await this.fetchData(page);
      }
    },

    async resetFilters() {
      this.selectedCategory = '';
      this.currentPage = 1;
      await this.fetchData();
      if (this.selectedOptions === 'default') {
        this.products = [...this.originalProducts];
      } else {
        this.sortProducts(this.selectedCategory, this.skipProducts(this.currentPage));
      }
    },

    skipProducts(page) {
      return (page - 1) * this.productsPerPage;
    }
  },

  mounted() {
    this.fetchData();
    window.addEventListener('scroll', this.returnToTop);
    this.debouncedSearchFn = debounce(async (query) => {
      await this.searchProducts(query);
    }, 400);
  },

  watch: {
    searchQuery(newQuery) {
      this.debouncedSearchFn(newQuery);
    },

    showFilterSidebar(val) {
      if (val) {
        document.body.classList.add('no-background-scroll');
      } else {
        document.body.classList.remove('no-background-scroll');
      }
    },

    showMobileSortPopup(val) {
      if (val) {
        document.body.classList.add('no-background-scroll');
      } else {
        document.body.classList.remove('no-background-scroll');
      }
    }
  },

  computed: {
    sortLabel() {
      switch (this.selectedOptions) {
        case 'price-asc':
          return 'Price: Low to High';
        case 'price-desc':
          return 'Price: High to Low';
        case 'title-asc':
          return 'Alphabetically: A to Z';
        case 'title-desc':
          return 'Alphabetically: Z to A';
        default:
          return 'Featured';
      }
    },

    pageCount() {
      return Math.ceil(this.totalProducts / this.productsPerPage);
    }
  }
}
</script>

<template>
  <div
    class="app-container !p-[32px] md:!pb-[15px] md:!pr-[170px] md:!pl-[170px] md:!pt-0 md:!pb-0 md:absolute md:top-0 md:left-0 md:right-0">
    <div class="navbar-container block pl-0 pr-0 !pt-[10px] !pb-[10px] md:!flex md:!pt-[10px] md:!pb-[10px]">
      <div class="input-container w-full">
        <input type="text"
          class="w-full md:!w-[300px] !p-[10px] md:!border-0 md:!rounded-[4px] !shadow-[0_0_4px_0_rgba(128,128,128,0.8)] leading-normal"
          v-model="searchQuery" placeholder="Search for a product...">
      </div>

    </div>
    <div class="filter-sort-container hidden-desktop flex flex-row !pt-[10px] !pb-[10px] md:!hidden">
      <div class="filter-container flex w-1/2">
        <span
          class="filter-button text-left flex justify-start items-center w-full h-[44px] bg-white border border-[#494949] text-[16px] tracking-normal justify-between !pl-[10px]"
          @click="showFilterSidebar = true"
          :class="{ 'active-filter !bg-[#494949] !text-white': this.selectedCategory }"
          v-if="!showFilterSidebar && !showMobileSortPopup">
          <svg aria-hidden="true" focusable="false" role="presentation"
            class="filter-icon active-filter-icon !ml-[18px] !mr-[10px] !stroke-[2px] fill-[#494949] stroke-white w-[20px]"
            :class="{ '!fill-white !stroke-[#494949]': !this.selectedCategory }" viewBox="0 0 64 64">
            <title>icon-filter</title>
            <path
              d="M48 42h10m-10 0a5 5 0 1 1-5-5 5 5 0 0 1 5 5ZM7 42h31M16 22H6m10 0a5 5 0 1 1 5 5 5 5 0 0 1-5-5Zm41 0H26">
            </path>
          </svg>
          Filter
        </span>
      </div>
      <div class="sort-container hidden-desktop relative !ml-[15px] flex justify-between w-1/2 md:!hidden">
        <div
          class="sort-button flex items-center w-full h-[44px] bg-white border border-[#494949] text-[16px] tracking-normal justify-between !pl-[10px]"
          @click="showMobileSortPopup = true" v-if="!showFilterSidebar && !showMobileSortPopup">
          <span class="sort-label-desktop hidden md:!inline">{{ sortLabel }}</span>
          <span class="sort-label-mobile inline text-[#494949]">Sort By</span>
          <svg xmlns="http://www.w3.org/2000/svg" width="25px" height="20px" viewBox="0 0 28 24">
            <g>
              <path fill="none" d="M0 0h24v24H0z" />
              <path d="M12 15l-4.243-4.243 1.415-1.414L12 12.172l2.828-2.829 1.415 1.414z" fill="#494949" />
            </g>
          </svg>
        </div>
        <div v-if="showMobileSortPopup"
          class="mobile-sort-popup-overlay fixed inset-0 bg-[#0006] flex items-end justify-center"
          @click="showMobileSortPopup = false">
          <div
            class="mobile-sort-popup bg-white w-full h-auto rounded-t-[8px] shadow-[0_-2px_16px_#00000001a] flex flex-col items-center border-l-[3px] border-b-[3px] border-r-[3px] border-[#dddddd]"
            @click.stop>
            <div
              class="mobile-sort-title h-[64px] !px-[24px] !py-[10px] w-full text-center uppercase tracking-[0.3em] text-[12.5px] font-normal leading-[44px] border-b border-b-[#dddddd]">
              Sort By</div>
            <ul class="mobile-sort-list flex flex-col w-full list-none justify-between text-center">
              <li v-for="option in sortOptions" :key="option.value"
                :class="{ 'selected-sort-option !py-[10px] !px-0 text-[#fff] bg-[#494949] text-[13px] !mb-[0.25em]': selectedOptions === option.value }"
                @click="selectedOptions = option.value; showMobileSortPopup = false; onSortChange()"
                class="mobile-sort-item-name !py-[10px] !px-0 !mb-[0.25em]">
                {{ option.label }}
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
    <div v-if="this.totalProducts > 0"
      class="total-products block text-center !pt-[5px] pl-0 pr-0 !pb-[5px] hidden-desktop md:!hidden">
      <span>{{ this.totalProducts > 1 ? this.totalProducts + ' products' : this.totalProducts + ' product'
      }}</span>
    </div>
    <div v-if="showFilterSidebar"
      class="sidebar-overlay inline fixed top-0 left-0 w-full h-full bg-[#0000004d] hidden-desktop md:!hidden"
      @click="showFilterSidebar = false">
    </div>
    <div
      class="filter-sidebar block fixed left-[-620px] top-0 w-[80%] h-full bg-white !p-[24px_16px_16px_16px] !shadow-[2px_0px_8px_rgba(0,0,0,0.15)] !transition-[left] !transition-normal !ease-[cubic-bezier(0.4,0,0.2,1)] !duration-[0.3s] !delay-[0s] overflow-y-auto z-1 hidden-desktop md:!hidden"
      :class="{ open: showFilterSidebar }">
      <div class="sidebar-header flex justify-between items-center !mb-[16px] !font-bold !text-[1.2em]">
        <span>Filter</span>
        <button v-if="selectedCategory" @click="resetFilters"
          :class="{ 'isReset block !font-bold bg-transparent border-0 text-[.8em] cursor-pointer w-full text-left text-[#494949] capitalize !pl-[160px]': selectedCategory }"
          style="margin: 10px 0 10px 0;">
          Reset
        </button>
        <button class="close-button st-bg-white !border-0" @click="showFilterSidebar = false">&times;</button>
      </div>
      <div class="sidebar-content border-b border-b-[#494949]">
        <div
          class="filter-item w-full flex justify-between items-end text-[0.8em] tracking-[0.3em] !pb-[10px] cursor-pointer !pt-[8px]"
          @click="getCategoriesList">
          <span id="category"
            class="bg-transparent border-0 text-[1.1em] cursor-pointer tracking-[0.3em] !w-full text-left">CATEGORY</span>
          <span class="svg-drop-down-icon">
            <svg xmlns="http://www.w3.org/2000/svg" width="14px" height="20px" viewBox="0 0 28 16" fill="none"
              :class="{ 'rotated rotate-180': showCategories }">
              <path fill-rule="evenodd" clip-rule="evenodd" stroke="#000" stroke-width="2"
                d="M12.7071 14.7071C12.3166 15.0976 11.6834 15.0976 11.2929 14.7071L6.29289 9.70711C5.90237 9.31658 5.90237 8.68342 6.29289 8.29289C6.68342 7.90237 7.31658 7.90237 7.70711 8.29289L12 12.5858L16.2929 8.29289C16.6834 7.90237 17.3166 7.90237 17.7071 8.29289C18.0976 8.68342 18.0976 9.31658 17.7071 9.70711L12.7071 14.7071Z"
                fill="none" />
            </svg>
          </span>
        </div>

        <ul v-if="showCategories" class="category-list">
          <li v-for="cat in categories" :key="cat"
            class="filter-list-items flex list-none cursor-pointer !text-[1.1em] leading-[1.4] !mb-[10px] !items-center md:hover:underline">
            <label class="filter-label flex items-center w-full cursor-pointer">
              <input type="radio" class="input-checkbox absolute opacity-0 h-0 w-0" v-model="selectedCategory"
                @change="onCategoryChange" :value="cat" />
              <span class="checkmark !border h-[16px] w-[16px] p-[2px] box-border inline-block absolute">
                <span
                  class="checkmark-inner relative inline-block w-[10px] h-[10px] bg-white !mb-[5px] !mr-[2px] !ml-[2px]"></span>
              </span>
              <span class="filter-name capitalize !pl-[30px]"
                :class="{ 'filter-name-selected !font-bold': selectedCategory === cat }">{{ cat }}
                ({{ categoryCounts[cat] }})</span>
            </label>
          </li>
        </ul>
      </div>
    </div>

    <div v-if="products && products.length > 0" class="mt-0 pl-0 md:!mt-[50px] md:!flex md:!leading-[normal]">
      <div class="hidden md:!block md:!w-auto">
        <ul class="list-none !pb-[10px] border-b border-black">
          <div
            class="filter-item flex justify-between items-end md:!w-[280px] text-[0.8em] tracking-[0.3em] !pb-[10px] cursor-pointer !pt-[8px]"
            style="border-top: none;" @click="getCategoriesList">
            <span id="category"
              class="bg-transparent border-0 text-[1.1em] cursor-pointer tracking-[0.3em] !w-full text-left">CATEGORY</span>
            <button v-show="this.selectedCategory" @click.stop="resetFilters"
              :class="{ 'isReset block font-bold !bg-transparent border-0 text-[0.8em] cursor-pointer !w-full text-left text-[#494949] capitalize !pl-[160px] md:!pl-[20px] md:!text-[1.1em] font-mundo tracking-normal': this.selectedCategory }">Reset</button>
            <span>
              <svg xmlns="http://www.w3.org/2000/svg" width="14px" height="20px" viewBox="0 0 28 16" fill="none"
                :class="{ 'transform rotate-180': showCategories }">
                <path fill-rule="evenodd" clip-rule="evenodd" stroke="#000" stroke-width="2"
                  d="M12.7071 14.7071C12.3166 15.0976 11.6834 15.0976 11.2929 14.7071L6.29289 9.70711C5.90237 9.31658 5.90237 8.68342 6.29289 8.29289C6.68342 7.90237 7.31658 7.90237 7.70711 8.29289L12 12.5858L16.2929 8.29289C16.6834 7.90237 17.3166 7.90237 17.7071 8.29289C18.0976 8.68342 18.0976 9.31658 17.7071 9.70711L12.7071 14.7071Z"
                  fill="none" />
              </svg>
            </span>
          </div>
          <ul v-if="showCategories">
            <li v-for="cat in categories" :key="cat"
              class="filter-list-items flex !list-none cursor-pointer !text-[1.1em] leading-[1.4] !mb-[10px] !items-center">
              <label class="flex items-center w-full cursor-pointer">
                <input type="radio" class="absolute opacity-0 cursor-pointer h-0 w-0" v-model="selectedCategory"
                  @change="onCategoryChange" :value="cat" />
                <span class="checkmark !border h-[16px] w-[16px] p-[2px] box-border inline-block absolute">
                  <span
                    class="checkmark-inner relative inline-block w-[10px] h-[10px] bg-white !mb-[5px] !mr-[2px] !ml-[2px]"></span>
                </span>
                <span class="capitalize !pl-[30px]" :class="{ '!font-bold': selectedCategory === cat }">{{ cat
                  }} ({{ categoryCounts[cat] }})</span>
              </label>
            </li>
          </ul>
        </ul>
      </div>
      <div class="right-content pl-0 md:!pl-[20px] md:!w-full">
        <div class="top-right-container mobile-hidden hidden md:!flex md:!justify-between md:!w-full md:!items-end">
          <span v-if="searchQuery" class="products-count md:!pb-[10px]">
            Showing {{ totalProducts }} {{ totalProducts === 1 ? 'result' : 'results' }} for "{{ searchQuery }}"
          </span>
          <span v-else class="products-count md:!pb-[10px]">{{ this.totalProducts }} products</span>
          <div class="sort-by-container md:!bg-white">
            <select id="sort-by"
              class="bg-white !p-[10px] !border !border-black !rounded-none h-full w-full cursor-pointer"
              @change="onSortChange" v-model="selectedOptions">
              <option value="default">Featured</option>
              <option value="price-asc">Price: Low to High</option>
              <option value="price-desc">Price: High to Low</option>
              <option value="title-asc">Alphabetically: A to Z</option>
              <option value="title-desc">Alphabetically: Z to A</option>
            </select>
          </div>
        </div>
        <ProductCard :products="products" />
        <div class="pagination flex justify-center cursor-pointer flex-wrap !pt-[30px]"
          v-if="this.totalProducts > this.productsPerPage">
          <div v-show="this.totalProducts > this.productsPerPage" v-for="page in pageCount" :key="page"
            class="page-item !pl-[10px] !pr-[10px] md:!pt-[8px] md:!pb-[8px] md:!pl-[12px] md:!pr-[12px]"
            @click="changePage(page)"
            :class="['page-item md:!pt-[8px] md:!pb-[8px] md:!pl-[12px] md:!pr-[12px]', { 'active-page md:opacity-30': currentPage === page }]">
            {{ page }}
          </div>
        </div>
      </div>
    </div>
    <div v-else class="loading-container flex flex-col items-center justify-center !pt-[10px] md:!pt-0">
      <img src="../download_1.png" alt="No results found image"
        class="loading-image pt-[200px] h-[300px] md:!pt-0 md:!h-[225px]">
      <div class="loading-message !pt-[20px] !font-bold !text-center">{{ `No products found for "${searchQuery}"` }}
      </div>
    </div>

    <div
      class="scroll-to-top fixed bottom-[20px] right-[20px] w-[40px] h-[40px] bg-white rounded-[50%] !opacity-[1] cursor-pointer"
      v-show="isVisible">
      <button class="scroll-to-top-btn !border-none !bg-[#808080] !h-full !w-full !cursor-pointer !rounded-[50%]"
        @click="scrollToTop()"><svg class="absolute top-[10px] left-[10px]" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"
          fill="#000000" height="20px" width="20px" version="1.1" id="Layer_1" viewBox="0 0 511.735 511.735"
          xml:space="preserve">
          <g>
            <g>
              <path
                d="M508.788,371.087L263.455,125.753c-4.16-4.16-10.88-4.16-15.04,0L2.975,371.087c-4.053,4.267-3.947,10.987,0.213,15.04    c4.16,3.947,10.667,3.947,14.827,0l237.867-237.76l237.76,237.76c4.267,4.053,10.987,3.947,15.04-0.213    C512.734,381.753,512.734,375.247,508.788,371.087z" />
            </g>
          </g>
        </svg></button>
    </div>
  </div>
</template>

<style>
@import "./style.css";
</style>
