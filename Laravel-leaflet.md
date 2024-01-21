<script>

            var map = L.map('map').setView([-0.048954, 109.33587], 15);

            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                attribution: '© OpenStreetMap contributors'
            }).addTo(map);

            var layerMaps = @json($maps);
            console.log('layerMaps', layerMaps);

            layerMaps.forEach(data => {
                const geojson = JSON.parse(data.geojson);

                const layer = L.geoJson(geojson).addTo(map); // Gantilah 'map' dengan variabel peta yang sesuai

                // Menambahkan event click pada layer
                layer.on('click', function (event) {
                    const popupContent = `
                        <p><strong>Address:</strong> ${data.address}</p>
                        <p><strong>Created At:</strong> ${data.created_at}</p>
                    `;

                    // Menampilkan popup dengan informasi yang diinginkan
                    layer.bindPopup(popupContent).openPopup();
                });
            });

        </script>