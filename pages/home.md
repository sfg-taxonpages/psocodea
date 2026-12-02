---
layout: blank
---

<script setup>
import SectionData from './components/Section/SectionData.vue'
</script>

<GalleryCarousel :depiction-id="[1288934,1288937,1288938,1288940,1288941,1288942,1288943,1288944]" citations height="750px">
  <div class="flex flex-col justify-center items-center w-full h-full bg-black/25 text-white gap-4 px-4 box-border">
    <span class="text-4xl font-medium">{{ app:project_name }}</span>
    <p class="text-lg sm:text-xl text-center container">A comprehensive source of knowledge about the world's Psocodea</p>
    <div class="mx-auto flex flex-col items-center mt-6 sm:mt-10 w-full">
      <autocomplete-otu class="w-full sm:w-96 text-base-content ml-2 sm:ml-0" placeholder="Search by taxon name" autofocus/>
         <p class="text-sm sm:text-base"><em>Explore! Try searching for any taxon from <router-link to="/otus/870927">Psocodea</router-link> or just type Phthiraptera to get started</em></p>
    </div>
  </div>
</GalleryCarousel>

<SectionData />
<hr class="border-base-muted" />
        
<div class="container mx-auto my-8 px-4 md:px-0 box-border">


The Psocodea Species File works to build a comprehensive source for knowledge about the world’s lice and booklice. Information found here includes valid names, synonyms, bibliographic data, specimen data, images, and distributions for lice and booklice of the world. Our site seeks to include and serve researchers in taxonomy, systematics, ecology, ethology, conservation, and evolution, as well as educators, policy makers, and citizen scientists. See our [About](about) page for an overview of the project, its data, the development and maintenance team, and details about how you can access the data, contribute, contact us, or get help.

</div>
