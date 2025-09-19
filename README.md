                    filteredSongs = songs.filter((_, index) => index % 2 === 0);
                }
                // Display the results
                songResults.innerHTML = '';
                filteredSongs.forEach(song => {
                    const songCard = document.createElement('div');
                    songCard.className = 'song-card';
                    
                    songCard.innerHTML = `
                        <div class="album-art">
                            <img src="${song.image}" alt="Album cover for ${song.title} by ${song.artist}">
                        </div>
                        <div class="song-info">
                            <div class="song-title">${song.title}</div>
                            <div class="song-artist">${song.artist}</div>
                            <div class="song-vibe">${song.vibe}</div>
                        </div>
                        <button class="play-btn">
                            <i class="fas fa-play"></i>
                        </button>
                    `;
                    
                    songResults.appendChild(songCard);
                });
            }
        });
    </script>
</body>
</html># Music-Generation-from-Image-Upload
