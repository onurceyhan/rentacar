<template>
  <section class="car-cards">
    <div class="cards-container">
      <div 
        v-for="car in cars" 
        :key="car.id" 
        class="car-card"
      >
        <div class="card-image">
          <img :src="car.image" :alt="car.name" />
        </div>
        <div class="card-content">
          <div class="card-price">{{ car.price }}/day</div>
          <button class="view-details-btn">View Details</button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const cars = ref([
  {
    id: 1,
    name: 'Luxury Sedan',
    price: '$99',
    image: 'https://images.unsplash.com/photo-1617531653332-bd46c24f2068?w=600&q=80'
  },
  {
    id: 2,
    name: 'Sports Car',
    price: '$149',
    image: 'https://images.unsplash.com/photo-1614162692292-7ac56d7f3c8a?w=600&q=80'
  },
  {
    id: 3,
    name: 'SUV',
    price: '$79',
    image: 'https://images.unsplash.com/photo-1519641471654-76ce0107ad1b?w=600&q=80'
  }
])
</script>

<style scoped>
.car-cards {
  max-width: 1400px;
  margin: 0 auto;
  padding: 4rem 2rem;
}

.cards-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2.5rem;
  justify-items: center;
}

.car-card {
  background-color: var(--white);
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  width: 100%;
  max-width: 400px;
}

.car-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.15);
}

.card-image {
  width: 100%;
  height: 280px;
  overflow: hidden;
  background-color: #f0f0f0;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.car-card:hover .card-image img {
  transform: scale(1.05);
}

.card-content {
  padding: 2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.25rem;
}

.card-price {
  font-size: 2rem;
  font-weight: 700;
  color: var(--text-dark);
}

.view-details-btn {
  width: 100%;
  padding: 0.875rem 2rem;
  background-color: var(--white);
  color: var(--text-dark);
  border: 2px solid var(--text-dark);
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.view-details-btn:hover {
  background-color: var(--primary-color);
  color: var(--white);
  border-color: var(--primary-color);
  transform: translateY(-2px);
}

.view-details-btn:active {
  transform: translateY(0);
}

@media (max-width: 768px) {
  .car-cards {
    padding: 3rem 1rem;
  }
  
  .cards-container {
    gap: 2rem;
  }
}
</style>

