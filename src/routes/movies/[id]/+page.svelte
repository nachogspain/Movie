<script>
  let { data } = $props();
  let movie = data.movie;
</script>

<a href="/movies">Back</a>
<h1>{movie.title}</h1>

<div class="details">
  <img src={movie.poster} alt={movie.title} />
  <div>
    <p>Jahr: {movie.year}</p>
    <p>Dauer: {movie.length}</p>
    <p><strong>Cast:</strong></p>
    <ul>
      {#each movie.actors as actor}
        <li>{actor}</li>
      {/each}
    </ul>
    <form method="POST" action="?/delete">
      <button type="submit">Delete Movie</button>
    </form>
  </div>
</div>

<style>
  .details {
    display: flex;
    gap: 2em;
    margin-top: 1em;
  }
  img {
    width: 200px;
  }
</style>
