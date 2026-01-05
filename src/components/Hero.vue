<template>
  <section class="hero">
    <div class="hero-overlay"></div>
    <div class="hero-content">
      <h1 class="hero-title">Find your perfect ride</h1>
      
      <div class="search-form">
        <div class="form-group">
          <label for="pickup-date" class="form-label">Pick-up Date</label>
          <input 
            type="text" 
            id="pickup-date" 
            class="form-input" 
            placeholder="Pick-up Date"
            onfocus="(this.type='date')"
          />
        </div>
        
        <div class="form-group">
          <label for="car-type" class="form-label">Car Type</label>
          <input 
            type="text" 
            id="car-type" 
            class="form-input" 
            placeholder="Car Type"
            list="car-types"
          />
          <datalist id="car-types">
            <option value="Sedan"></option>
            <option value="SUV"></option>
            <option value="Sports Car"></option>
            <option value="Luxury"></option>
          </datalist>
        </div>
        
        <button class="find-btn">Find Car</button>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.hero {
  position: relative;
  height: 500px;
  background-image: url('https://images.unsplash.com/photo-1618843479313-40f8afb4b4d8?w=1600&q=80');
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to bottom, rgba(0,0,0,0.4), rgba(0,0,0,0.3));
}

.hero-content {
  position: relative;
  z-index: 10;
  text-align: center;
  max-width: 1200px;
  width: 100%;
  padding: 0 2rem;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: 3rem;
  text-shadow: 2px 2px 8px rgba(0,0,0,0.3);
}

.search-form {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  padding: 2.5rem;
  border-radius: 12px;
  display: flex;
  gap: 1.5rem;
  align-items: flex-end;
  box-shadow: 0 8px 32px rgba(0,0,0,0.2);
}

.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  text-align: left;
}

.form-label {
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--text-dark);
  margin-bottom: 0.5rem;
}

.form-input {
  padding: 0.875rem 1rem;
  border: 1px solid #d0d0d0;
  border-radius: 6px;
  font-size: 1rem;
  font-family: 'Poppins', sans-serif;
  transition: border-color 0.3s ease;
  background-color: var(--white);
}

.form-input:focus {
  outline: none;
  border-color: var(--primary-color);
}

.find-btn {
  padding: 0.875rem 2.5rem;
  background-color: var(--primary-color);
  color: var(--white);
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s ease, transform 0.2s ease;
  white-space: nowrap;
}

.find-btn:hover {
  background-color: var(--secondary-color);
  transform: translateY(-2px);
}

.find-btn:active {
  transform: translateY(0);
}

@media (max-width: 968px) {
  .hero-title {
    font-size: 2.5rem;
  }
  
  .search-form {
    flex-direction: column;
    padding: 2rem;
  }
  
  .find-btn {
    width: 100%;
  }
}

@media (max-width: 568px) {
  .hero {
    height: 400px;
  }
  
  .hero-title {
    font-size: 2rem;
    margin-bottom: 2rem;
  }
  
  .search-form {
    padding: 1.5rem;
  }
}
</style>

