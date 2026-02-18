import { useState, useCallback, useEffect } from "react";
import FileUploadZone from "@/components/FileUploadZone";
import FileList, { type MediaFile } from "@/components/FileList";
import { Music, Video, Loader2 } from "lucide-react";
import { useToast } from "@/hooks/use-toast";
import {
  fetchMediaFiles,
  uploadMediaFile,
  updateMediaFile,
  uploadThumbnail,
  deleteMediaFile,
  getPublicUrl,
  type DbMediaFile,
} from "@/lib/media-storage";

function dbToLocal(db: DbMediaFile): MediaFile {
  return {
    id: db.id,
    name: db.name,
    size: db.size,
    type: db.type,
    url: getPublicUrl(db.storage_path),
    title: db.title,
    description: db.description,
    thumbnail: db.thumbnail_path ? getPublicUrl(db.thumbnail_path) : undefined,
    thumbnailPath: db.thumbnail_path ?? undefined,
  };
}

const Index = () => {
  const [files, setFiles] = useState<MediaFile[]>([]);
  const [filter, setFilter] = useState<"all" | "audio" | "video">("all");
  const [loading, setLoading] = useState(true);
  const [uploading, setUploading] = useState(false);
  const { toast } = useToast();

  // Load files on mount
  useEffect(() => {
    fetchMediaFiles()
      .then((dbFiles) => setFiles(dbFiles.map(dbToLocal)))
      .catch(() => toast({ title: "Error al cargar archivos", variant: "destructive" }))
      .finally(() => setLoading(false));
  }, []);

  const handleFilesAdded = useCallback(async (newFiles: File[]) => {
    setUploading(true);
    try {
      const uploaded: MediaFile[] = [];
      for (const file of newFiles) {
        const db = await uploadMediaFile(file);
        uploaded.push(dbToLocal(db));
      }
      setFiles((prev) => [...uploaded, ...prev]);
      toast({ title: `${uploaded.length} archivo(s) subido(s)` });
    } catch {
      toast({ title: "Error al subir archivos", variant: "destructive" });
    } finally {
      setUploading(false);
    }
  }, [toast]);

  const handleDelete = useCallback(async (id: string) => {
    const file = files.find((f) => f.id === id);
    if (!file) return;
    // Build a minimal DbMediaFile for deletion
    const dbFile: DbMediaFile = {
      id: file.id,
      name: file.name,
      size: file.size,
      type: file.type,
      storage_path: "", // we need the actual storage_path
      title: file.title,
      description: file.description,
      thumbnail_path: file.thumbnailPath ?? null,
      created_at: "",
    };
    // Re-fetch to get storage_path
    try {
      const allDb = await fetchMediaFiles();
      const match = allDb.find((d) => d.id === id);
      if (match) {
        await deleteMediaFile(match);
      }
      setFiles((prev) => prev.filter((f) => f.id !== id));
    } catch {
      toast({ title: "Error al eliminar", variant: "destructive" });
    }
  }, [files, toast]);

  const handleUpdate = useCallback(async (id: string, updates: any) => {
    // Handle thumbnail file upload
    if (updates._thumbnailFile) {
      const file = updates._thumbnailFile as File;
      try {
        const thumbPath = await uploadThumbnail(file);
        await updateMediaFile(id, { thumbnail_path: thumbPath });
        setFiles((prev) =>
          prev.map((f) =>
            f.id === id ? { ...f, thumbnail: getPublicUrl(thumbPath), thumbnailPath: thumbPath } : f
          )
        );
      } catch {
        toast({ title: "Error al subir imagen", variant: "destructive" });
      }
      return;
    }

    // Handle title/description updates
    const dbUpdates: Record<string, string> = {};
    if (updates.title !== undefined) dbUpdates.title = updates.title;
    if (updates.description !== undefined) dbUpdates.description = updates.description;

    if (Object.keys(dbUpdates).length > 0) {
      try {
        await updateMediaFile(id, dbUpdates);
      } catch {
        toast({ title: "Error al actualizar", variant: "destructive" });
      }
    }
    setFiles((prev) => prev.map((f) => (f.id === id ? { ...f, ...updates } : f)));
  }, [toast]);

  const filtered = files.filter((f) => {
    if (filter === "audio") return f.type.startsWith("audio/");
    if (filter === "video") return f.type.startsWith("video/");
    return true;
  });

  const audioCount = files.filter((f) => f.type.startsWith("audio/")).length;
  const videoCount = files.filter((f) => f.type.startsWith("video/")).length;

  return (
    <div className="min-h-screen bg-background">
      <header className="border-b border-border bg-card/80 backdrop-blur-sm sticky top-0 z-10">
        <div className="max-w-3xl mx-auto px-4 py-5 flex items-center gap-3">
          <div className="p-2 rounded-lg bg-primary text-primary-foreground">
            <Music className="w-5 h-5" />
          </div>
          <div>
            <h1 className="text-xl font-heading font-bold text-foreground">MediaBox</h1>
            <p className="text-xs text-muted-foreground">Sube y descarga archivos multimedia</p>
          </div>
        </div>
      </header>

      <main className="max-w-3xl mx-auto px-4 py-8 space-y-8">
        {/* Page description */}
        <section className="bg-card border border-border rounded-xl p-6">
          <h2 className="text-lg font-heading font-semibold text-foreground mb-2">
            Bienvenido a MediaBox
          </h2>
          <p className="text-sm text-muted-foreground leading-relaxed">
            MediaBox es una plataforma para compartir archivos de audio y video. Sube tus archivos multimedia,
            agrega títulos, descripciones e imágenes de portada, y compártelos con quien quieras.
            Todos los archivos se guardan de forma persistente y están disponibles para que cualquier
            visitante pueda reproducirlos y descargarlos.
          </p>
        </section>

        <section>
          <FileUploadZone onFilesAdded={handleFilesAdded} />
          {uploading && (
            <div className="flex items-center gap-2 mt-3 text-sm text-muted-foreground">
              <Loader2 className="w-4 h-4 animate-spin" />
              Subiendo archivos...
            </div>
          )}
        </section>

        <section>
          <div className="flex items-center justify-between mb-4">
            <h2 className="text-lg font-heading font-semibold text-foreground">
              Tus archivos
              {files.length > 0 && (
                <span className="text-sm font-normal text-muted-foreground ml-2">({files.length})</span>
              )}
            </h2>
            {files.length > 0 && (
              <div className="flex gap-1 bg-secondary rounded-lg p-1">
                <button
                  onClick={() => setFilter("all")}
                  className={`text-xs font-medium px-3 py-1.5 rounded-md transition-colors ${filter === "all" ? "bg-card text-foreground shadow-sm" : "text-muted-foreground hover:text-foreground"}`}
                >
                  Todos ({files.length})
                </button>
                <button
                  onClick={() => setFilter("audio")}
                  className={`text-xs font-medium px-3 py-1.5 rounded-md transition-colors flex items-center gap-1 ${filter === "audio" ? "bg-card text-foreground shadow-sm" : "text-muted-foreground hover:text-foreground"}`}
                >
                  <Music className="w-3 h-3" /> Audio ({audioCount})
                </button>
                <button
                  onClick={() => setFilter("video")}
                  className={`text-xs font-medium px-3 py-1.5 rounded-md transition-colors flex items-center gap-1 ${filter === "video" ? "bg-card text-foreground shadow-sm" : "text-muted-foreground hover:text-foreground"}`}
                >
                  <Video className="w-3 h-3" /> Video ({videoCount})
                </button>
              </div>
            )}
          </div>
          {loading ? (
            <div className="flex items-center justify-center py-16 text-muted-foreground">
              <Loader2 className="w-8 h-8 animate-spin" />
            </div>
          ) : (
            <FileList files={filtered} onDelete={handleDelete} onUpdate={handleUpdate} />
          )}
        </section>
      </main>
    </div>
  );
};

export default Index;
