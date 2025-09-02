<template>
<footer class="footer">
    <div class="footer-content">
        <p>© 2024 Mi Aplicación Vue. Todos los derechos reservados.</p>
    </div>
</footer>
</template>

<script>
export default {
name: 'MiFooter'
}
</script>

<style scoped>
.footer {
    width: 100%;
    background: #222;
    color: #fff;
    text-align: center;
    padding: 20px 0;
    position: fixed;
    left: 0;
    bottom: 0;
}
.footer-content {
    font-size: 1rem;
}   
</style>