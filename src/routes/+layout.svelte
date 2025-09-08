<script>
	import favicon from '$lib/assets/favicon.svg';
	import { onMount } from 'svelte';

	let { children } = $props();

	onMount(()=> {
		import ('bootstrap/dist/css/bootstrap.min.css');
		import ('bootstrap/dist/js/bootstrap.bundle.min.js');
	});
</script>


<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<nav id="main-header" class="navbar navbar-expand-lg px-5 py-3 bg-primary" data-bs-theme="dark">
	<div class="container-fluid d-flex justify-content-between">
		<a class="navbar-brand" href="/">Masjen</a>
		<button
			class="navbar-toggler"
			type="button"
			data-bs-toggle="collapse"
			data-bs-target="#navbarNav"
			aria-controls="navbarNav"
			aria-expanded="false"
			aria-label="Toggle navigation"
		>
			<span class="navbar-toggler-icon"></span>
		</button>
		<div class="collapse navbar-collapse justify-content-end" id="navbarNav">
			<ul class="navbar-nav">
				<li class="nav-item">
					<a class="nav-link active" aria-current="page" href="/">Home</a>
				</li>
				<li class="nav-item">
					<a class="nav-link" href="/about">About</a>
				</li>
				<li class="nav-item">
					<a class="nav-link" href="/projects">Project</a>
				</li>
				<li class="nav-item">
					<a class="nav-link" href="contact">Contact</a>
				</li>
			</ul>
		</div>
	</div>
</nav>

{@render children?.()}
