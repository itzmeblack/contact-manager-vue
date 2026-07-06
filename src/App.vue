<template>
  <div class="app-bg">

    <div class="container py-5">

      <div class="hero shadow-lg mb-5">

        <h1>
          <i class="bi bi-person-lines-fill me-2"></i>
          Gestionnaire de Contacts
        </h1>

        <p class="mb-0">
          Gérez facilement vos contacts avec Vue.js
        </p>

      </div>

      <div class="card custom-card mb-4">

        <div class="card-body">

          <div class="d-flex justify-content-between align-items-center mb-4">

            <h3>
              <i class="bi bi-person-plus-fill me-2"></i>
              {{ editingId === null ? 'Ajouter un contact' : 'Modifier le contact' }}
            </h3>

            <span class="badge bg-primary fs-6">

              {{ contacts.length }} Contact(s)

            </span>

          </div>

          <div class="row g-3">

            <div class="col-md-4">

              <input
                v-model="form.name"
                class="form-control"
                placeholder="Nom">

            </div>

            <div class="col-md-4">

              <input
                v-model="form.email"
                class="form-control"
                placeholder="Email">

            </div>

            <div class="col-md-4">

              <input
                v-model="form.phone"
                class="form-control"
                placeholder="Téléphone">

            </div>

          </div>

          <div class="mt-4">

            <button
              v-if="editingId === null"
              class="btn btn-success px-4"
              @click="addContact">

              <i class="bi bi-plus-circle me-2"></i>

              Ajouter

            </button>

            <button
              v-else
              class="btn btn-warning px-4"
              @click="updateContact">

              <i class="bi bi-pencil-square me-2"></i>

              Mettre à jour

            </button>

          </div>

        </div>

      </div>

      <div class="card custom-card mb-4">

        <div class="card-body">

          <div class="input-group">

            <span class="input-group-text">

              <i class="bi bi-search"></i>

            </span>

            <input
              class="form-control"
              v-model="search"
              placeholder="Rechercher un contact...">

          </div>

        </div>

      </div>

      <div v-if="loading" class="alert alert-info">

        Chargement...

      </div>

      <div v-if="error" class="alert alert-danger">

        {{ error }}

      </div>

      <div class="row">

        <div
          class="col-lg-6 mb-4"
          v-for="contact in filteredContacts"
          :key="contact.id">

          <div class="card contact-card h-100">

            <div class="card-body">

              <h4>

                <i class="bi bi-person-circle me-2 text-primary"></i>

                {{ contact.name }}

              </h4>

              <hr>

              <p>

                <i class="bi bi-envelope-fill text-danger me-2"></i>

                {{ contact.email }}

              </p>

              <p>

                <i class="bi bi-telephone-fill text-success me-2"></i>

                {{ contact.phone }}

              </p>

            </div>

            <div class="card-footer bg-white border-0">

              <button
                class="btn btn-primary me-2"
                @click="editContact(contact)">

                <i class="bi bi-pencil"></i>

                Modifier

              </button>

              <button
                class="btn btn-danger"
                @click="deleteContact(contact.id)">

                <i class="bi bi-trash"></i>

                Supprimer

              </button>

            </div>

          </div>

        </div>

      </div>

    </div>

  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'

const contacts = ref([])
const loading = ref(true)
const error = ref('')

const search = ref('')
const editingId = ref(null)

const form = ref({
  name: '',
  email: '',
  phone: ''
})

const filteredContacts = computed(() => {
  return contacts.value.filter(contact =>
    contact.name.toLowerCase().includes(search.value.toLowerCase()) ||
    contact.email.toLowerCase().includes(search.value.toLowerCase()) ||
    contact.phone.includes(search.value)
  )
})

const loadContacts = async () => {
  try {
    const response = await axios.get('http://localhost:3000/contacts')
    contacts.value = response.data
  } catch (err) {
    error.value = "Impossible de récupérer les contacts."
  } finally {
    loading.value = false
  }
}

const addContact = async () => {

  if (!form.value.name || !form.value.email || !form.value.phone) {
    alert("Tous les champs sont obligatoires.")
    return
  }

  await axios.post(
    'http://localhost:3000/contacts',
    form.value
  )

  form.value = {
    name: '',
    email: '',
    phone: ''
  }

  loadContacts()
}

const editContact = (contact) => {

  editingId.value = contact.id

  form.value = {
    name: contact.name,
    email: contact.email,
    phone: contact.phone
  }

}

const updateContact = async () => {

  await axios.put(
    `http://localhost:3000/contacts/${editingId.value}`,
    form.value
  )

  editingId.value = null

  form.value = {
    name: '',
    email: '',
    phone: ''
  }

  loadContacts()

}

const deleteContact = async (id) => {

  if (!confirm("Voulez-vous supprimer ce contact ?"))
    return

  await axios.delete(
    `http://localhost:3000/contacts/${id}`
  )

  loadContacts()

}

onMounted(loadContacts)
</script>
<style>

body{
  margin:0;
  font-family:Segoe UI,sans-serif;
}

.app-bg{
  min-height:100vh;
  background:linear-gradient(135deg,#0d6efd,#6f42c1);
}

.hero{
  color:white;
  text-align:center;
  padding:50px;
  border-radius:25px;
  background:rgba(255,255,255,.12);
  backdrop-filter:blur(10px);
}

.hero h1{
  font-weight:700;
}

.custom-card{
  border:none;
  border-radius:20px;
  box-shadow:0 15px 40px rgba(0,0,0,.12);
}

.contact-card{
  border:none;
  border-radius:20px;
  transition:.35s;
  box-shadow:0 10px 25px rgba(0,0,0,.12);
}

.contact-card:hover{
  transform:translateY(-8px);
  box-shadow:0 20px 45px rgba(0,0,0,.2);
}

.form-control{
  border-radius:12px;
}

.btn{
  border-radius:12px;
}

.card-footer{
  padding-bottom:20px;
}
</style>