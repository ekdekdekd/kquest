<script lang="ts">
	const url = 'https://kquest.ekddigital.com/';
	const title = 'KINGDOM Quest — Learning, made unforgettable';
	const description =
		'Create joyful learning quests, play together, and turn practice into progress.';
	const image = `${url}share.png`;
	const structuredData = JSON.stringify({
		'@context': 'https://schema.org',
		'@type': 'WebApplication',
		name: 'KINGDOM Quest',
		url,
		description,
		image,
		applicationCategory: 'EducationalApplication',
		operatingSystem: 'Any',
		publisher: { '@type': 'Organization', name: 'EKD Digital', url: 'https://ekddigital.com' }
	});
	// Fixed values only, so it is safe to inject as markup.
	const structuredDataTag = `<script type="application/ld+json">${structuredData}</${'script'}>`;
</script>

<svelte:head>
	<title>{title}</title>
	<link rel="canonical" href={url} />
	<meta property="og:type" content="website" />
	<meta property="og:site_name" content="KINGDOM Quest" />
	<meta property="og:title" content={title} />
	<meta property="og:description" content={description} />
	<meta property="og:url" content={url} />
	<meta property="og:image" content={image} />
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="630" />
	<meta property="og:image:alt" content="KINGDOM Quest: make learning feel like an adventure" />
	<meta name="twitter:card" content="summary_large_image" />
	<!-- eslint-disable-next-line svelte/no-at-html-tags -->
	{@html structuredDataTag}
</svelte:head>
